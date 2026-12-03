# Módulo 4 — Contratos de API (StockFlow MVP)

> **Padrão Arquitetural:** Especificação formal de entradas, saídas, headers e tratamento padronizado de exceções (RFC 7807) para o StockFlow MVP.

---

## 1. Convenções Globais & Headers

- `Content-Type`: `application/json` (para requisições com payload)
- `Authorization`: `Bearer <ACCESS_TOKEN_JWT>` (obrigatório em todos os endpoints privados)
- `X-Organization-Id`: `<int>` (opcional):
    - **Presente:** Executa a operação no contexto da organização informada. Valida permissão na tabela `organization_members`. Caso o usuário não pertença à organização, retorna `HTTP 403 Forbidden`.
    - **Ausente:** Assume contexto de **Conta Pessoal** (`organization_id = NULL`).
- `Idempotency-Key`: `<UUID>` (opcional em transações de checkout de pedidos)
---

## 2. Padrão Global de Erros: RFC 7807 (Problem Details)

Todas as respostas de erro HTTP (status codes 4xx e 5xx) utilizam o Content-Type `application/problem+json` e seguem a estrutura única abaixo:

### Schema Universal: `ProblemDetails`

```python
from pydantic import BaseModel, HttpUrl
from typing import Optional, List, Dict, Any

class InvalidParam(BaseModel):
    field: str
    reason: str

class ProblemDetails(BaseModel):
    type: str  # URI canônica identificando o tipo de erro (ex: https://stockflow.com/errors/not-found)
    title: str  # Resumo curto e legível do erro em português
    status: int  # Código HTTP correspondente
    detail: str  # Descrição detalhada do erro ou contexto específico da ocorrência
    instance: str  # Rota/URI onde o erro ocorreu (ex: /api/v1/orders)
    invalid_params: Optional[List[InvalidParam]] = []  # Detalhes de validação (HTTP 422)
```
### Matriz de Mapeamento: Exceções de Domínio ➔ Status HTTP

| Erro de Domínio | Status HTTP | Código RFC 7807 (`type`) | Motivo / Regra de Negócio |
| :--- | :--- | :--- | :--- |
| **Credenciais Inválidas** | `401 Unauthorized` | `/errors/invalid-credentials` | Senha ou e-mail incorreto no login |
| **Acesso Negado (RBAC)** | `403 Forbidden` | `/errors/forbidden` | Usuário sem cargo ou membro de outra org |
| **Recurso Não Encontrado** | `404 Not Found` | `/errors/not-found` | ID de produto, anúncio ou pedido inexistente |
| **Conflito de Unicidade** | `409 Conflict` | `/errors/already-exists` | CPF, CNPJ ou e-mail duplicado (RN-IAM-001) |
| **Conflito de Estoque** | `409 Conflict` | `/errors/insufficient-stock` | Saldo insuficiente no lock pessimista (RN-ORD-001) |
| **Autocompra Bloqueada** | `409 Conflict` | `/errors/self-purchase` | Usuário tentando comprar oferta própria (RN-ORD-003) |
| **Erro de Validação** | `422 Unprocessable Entity` | `/errors/validation-error` | Formato incorreto capturado pelo Pydantic |

## 3. Envelope Padrão de Paginação

> **Conceito:** Em vez de retornar listas soltas em endpoints volumosos, a API encapsula a resposta em um "envelope" canônico que informa o total de páginas e registros encontrados. Isso permite que o frontend construa tabelas paginadas sem sobrecarregar a memória do navegador ou do banco de dados.

### 3.1. Parâmetros de Entrada (Query Parameters)

- `page`: Inteiro indicando a página desejada (Padrão: `1`, Mínimo: `1`).
- `size`: Inteiro indicando a quantidade de registros por página (Padrão: `20`, Mínimo: `1`, Máximo: `100`).

### 3.2. Estrutura do JSON de Resposta

```json
{
  "items": [... ],
  "total": 120,
  "page": 1,
  "size": 20,
  "pages": 6
}
```

### 3.3. Schema Universal em Pydantic V2

> **Nota de Engenharia (`Generic[T]`):** O `TypeVar("T")` funciona como um "coringa" tipado. Ele permite reutilizar exatamente a mesma classe de paginação para produtos, pedidos ou usuários (`PageResponse[ProductResponse]`, `PageResponse[UserResponse]`), mantendo 100% da tipagem forte no FastAPI e na documentação Swagger.

```python
from typing import Generic, TypeVar, List
from pydantic import BaseModel, Field

# Tipo genérico coringa para envelopar qualquer lista de dados
T = TypeVar("T")

class PageResponse(BaseModel, Generic[T]):
    items: List[T] = Field(..., description="Lista de registros retornados na página atual")
    total: int = Field(..., description="Total absoluto de registros encontrados no banco", examples=[120])
    page: int = Field(..., description="Número da página atual (iniciando em 1)", examples=[1])
    size: int = Field(..., description="Quantidade máxima de itens por página", examples=[20])
    pages: int = Field(..., description="Total de páginas calculadas (total / size)", examples=[6])
```

## 4. Domínio IAM & Autenticação (Módulo 1)

> **Separação de DTOs (Data Transfer Objects):**
> 
> - **Schemas de Entrada (`Request`):** Validam e higienizam o que chega da internet, impedindo formatações inválidas antes de tocar na camada de serviço.
> - **Schemas de Saída (`Response`):** Blindam a resposta da API, garantindo que colunas sensíveis (como `password_hash`) nunca vazem no JSON de resposta.

### 4.1. Catálogo Formal de Endpoints RESTful

| **Método** | **Endpoint (URI)** | **Autenticação** | **Contexto Ativo** | **Descrição do Fluxo** | **Sucesso** | **Erros Mapeados (RFC 7807)** |
| --- | --- | --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Pública | Não aplicável | Registro inicial de usuário (RF-001) | `201 Created` | `409 Conflict`, `422 Unprocessable` |
| `POST` | `/api/v1/auth/login` | Pública | Não aplicável | Login e emissão de token JWT (RF-002) | `200 OK` | `401 Unauthorized` |
| `GET` | `/api/v1/users/me` | Bearer JWT | Conta Pessoal | Consulta do perfil autenticado | `200 OK` | `401 Unauthorized` |
| `POST` | `/api/v1/organizations` | Bearer JWT | Pessoal ➔ Criação | Cria oficina/loja; criador vira ADMIN (RF-003) | `201 Created` | `409 Conflict`, `422 Unprocessable` |
| `GET` | `/api/v1/users/me/organizations` | Bearer JWT | Conta Pessoal | Lista organizações em que o usuário é membro (RF-005) | `200 OK` | `401 Unauthorized` |
| `POST` | `/api/v1/organizations/{id}/members` | Bearer JWT | Exige `ADMIN` na Org | Vincula colaborador com papel RBAC (RF-004) | `201 Created` | `403 Forbidden`, `404 Not Found`, `409 Conflict` |

### 4.2. Schemas Pydantic V2 de Entrada e Saída (IAM)

```python
from datetime import datetime
from enum import Enum
from typing import Optional
from pydantic import BaseModel, EmailStr, Field, field_validator
import re

# ================================================================
# ENUMS DE DOMÍNIO
# ================================================================
class RoleEnum(str, Enum):
    """Papéis de controle de acesso baseados em função (RBAC - RN-IAM-004)."""
    ADMIN = "ADMIN"
    SELLER = "SELLER"
    INVENTORY_MANAGER = "INVENTORY_MANAGER"

# ================================================================
# SCHEMAS DE AUTENTICAÇÃO E USUÁRIOS
# ================================================================
class UserRegisterRequest(BaseModel):
    """Schema de entrada para cadastro de pessoa física (RF-001)."""
    full_name: str = Field(..., min_length=3, max_length=150, examples=["Carlos da Silva"])
    email: EmailStr = Field(..., examples=["carlos@silvaauto.com.br"])
    password: str = Field(..., min_length=8, max_length=64, description="Senha em texto puro a ser convertida em hash seguro")
    cpf: str = Field(..., description="CPF com ou sem pontuação (ex: 123.456.789-00 ou 12345678900)")
    phone: str = Field(..., min_length=10, max_length=20, examples=["11999998888"])
    postal_code: str = Field(..., min_length=8, max_length=9, examples=["12900000"])
    city: str = Field(..., min_length=2, max_length=100, examples=["Bragança Paulista"])
    state: str = Field(..., min_length=2, max_length=2, examples=["SP"])

    @field_validator("cpf")
    @classmethod
    def sanitize_cpf(cls, v: str) -> str:
        """Sanitização: Remove pontuações e valida se contém exatamente 11 dígitos numéricos."""
        clean = re.sub(r"\D", "", v)
        if len(clean) != 11:
            raise ValueError("O CPF deve conter exatamente 11 dígitos numéricos.")
        return clean

    @field_validator("postal_code")
    @classmethod
    def sanitize_cep(cls, v: str) -> str:
        """Sanitização: Remove traços do CEP salvando apenas os 8 dígitos."""
        clean = re.sub(r"\D", "", v)
        if len(clean) != 8:
            raise ValueError("O CEP deve conter exatamente 8 dígitos numéricos.")
        return clean

class UserResponse(BaseModel):
    """Schema de saída: devolve dados do usuário omitindo o password_hash."""
    id: int
    full_name: str
    email: str
    cpf: str
    phone: str
    city: str
    state: str
    created_at: datetime

    class Config:
        from_attributes = True

class LoginRequest(BaseModel):
    """Credenciais para obtenção de crachá digital JWT."""
    email: EmailStr
    password: str

class TokenResponse(BaseModel):
    """Estrutura do token retornado no login com sucesso."""
    access_token: str
    token_type: str = "bearer"
    expires_in_seconds: int = 3600

# ================================================================
# SCHEMAS DE ORGANIZAÇÕES E MEMBROS
# ================================================================
class OrganizationCreateRequest(BaseModel):
    """Schema de entrada para criação de oficina, autopeças ou empresa (RF-003)."""
    trade_name: str = Field(..., min_length=2, max_length=150, examples=["Auto Peças Silva"])
    legal_name: str = Field(..., min_length=2, max_length=200, examples=["Silva & Filhos Autopeças Ltda"])
    cnpj: str = Field(..., description="CNPJ com ou sem pontuação (14 dígitos numéricos)")
    phone: str = Field(..., min_length=10, max_length=20, examples=["1140330000"])
    postal_code: str = Field(..., min_length=8, max_length=9, examples=["12900000"])
    city: str = Field(..., min_length=2, max_length=100, examples=["Bragança Paulista"])
    state: str = Field(..., min_length=2, max_length=2, examples=["SP"])

    @field_validator("cnpj")
    @classmethod
    def sanitize_cnpj(cls, v: str) -> str:
        """Sanitização: Remove pontuações e valida se contém exatamente 14 dígitos."""
        clean = re.sub(r"\D", "", v)
        if len(clean) != 14:
            raise ValueError("O CNPJ deve conter exatamente 14 dígitos numéricos.")
        return clean

class OrganizationResponse(BaseModel):
    """Schema de saída com dados públicos e cadastrais da empresa."""
    id: int
    trade_name: str
    legal_name: str
    cnpj: str
    city: str
    state: str
    created_at: datetime

    class Config:
        from_attributes = True

class AddMemberRequest(BaseModel):
    """Entrada para associar um colaborador à organização (RF-004)."""
    user_id: int = Field(..., gt=0, description="ID do usuário a ser incluído")
    role: RoleEnum = Field(..., description="Papel RBAC atribuído (ADMIN, SELLER, INVENTORY_MANAGER)")

class MemberResponse(BaseModel):
    """Confirmação de vínculo entre usuário e organização."""
    id: int
    organization_id: int
    user_id: int
    role: RoleEnum
    created_at: datetime

    class Config:
        from_attributes = True
```

---

## 5. Domínio Catálogo, Veículos & Compatibilidade (Módulo 2)

### 5.1. Catálogo de Endpoints RESTful

| Método | URI | Autenticação | Contexto / Role | Descrição | Status Sucesso | Erros Mapeados |
| --- | --- | --- | --- | --- | --- | --- |
| `GET` | `/api/v1/vehicles/brands` | Pública | Global | Lista marcas canônicas de veículos | `200 OK` | — |
| `GET` | `/api/v1/vehicles/brands/{id}/models` | Pública | Global | Lista modelos da marca especificada | `200 OK` | `404 Not Found` |
| `GET` | `/api/v1/vehicles/lookup` | Pública | Global | Consulta versões, motorização e anos | `200 OK` | `422 Unprocessable` |
| `POST` | `/api/v1/listings/atomic` | Bearer JWT | `ADMIN`, `SELLER`, `INVENTORY` | Criação atômica de Produto e Anúncio | `201 Created` | `403 Forbidden`, `422 Unprocessable` |
| `GET` | `/api/v1/listings/search` | Pública | Global | Busca combinada por veículo, local e preço | `200 OK` (Paginado) | `422 Unprocessable` |
| `GET` | `/api/v1/listings/{id}` | Pública | Global | Detalhes do anúncio com compatibilidades | `200 OK` | `404 Not Found` |
| `PATCH` | `/api/v1/listings/{id}/status` | Bearer JWT | Dono ou Membro da Org | Altera status (ACTIVE, PAUSED) | `200 OK` | `403 Forbidden`, `422 Unprocessable` |

---

### 5.2. Schemas Pydantic V2 de Entrada e Saída

```python
from datetime import datetime
from decimal import Decimal
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel, Field, model_validator

# --- ENUMS DE DOMÍNIO ---
class ItemConditionEnum(str, Enum):
    NEW = "NEW"
    USED = "USED"

class ListingStatusEnum(str, Enum):
    DRAFT = "DRAFT"
    ACTIVE = "ACTIVE"
    PAUSED = "PAUSED"
    OUT_OF_STOCK = "OUT_OF_STOCK"

# --- SCHEMAS DE VEÍCULOS (BASE CANÔNICA) ---
class VehicleBrandResponse(BaseModel):
    id: int
    name: str

    class Config:
        from_attributes = True

class VehicleModelResponse(BaseModel):
    id: int
    brand_id: int
    name: str

    class Config:
        from_attributes = True

class VehicleResponse(BaseModel):
    id: int
    model_id: int
    engine_version: Optional[str] = None
    year_start: Optional[int] = None
    year_end: Optional[int] = None

    class Config:
        from_attributes = True

# --- SCHEMAS DE PRODUTOS & COMPATIBILIDADE ---
class ProductCreateNested(BaseModel):
    name: str = Field(..., min_length=3, max_length=200)
    part_number: Optional[str] = Field(None, max_length=100)
    manufacturer: Optional[str] = Field(None, max_length=100)
    compatible_vehicle_ids: List[int] = Field(
        default_factory=list,
        description="IDs canônicos de veículos da tabela vehicles"
    )

class ProductResponse(BaseModel):
    id: int
    name: str
    part_number: Optional[str]
    manufacturer: Optional[str]
    compatible_vehicles: List[VehicleResponse] = []
    created_at: datetime

    class Config:
        from_attributes = True

# --- SCHEMAS DE ANÚNCIOS (LISTINGS) ---
class ListingAtomicCreateRequest(BaseModel):
    """Permite vincular a um produto existente ou criar um novo atomicamente."""
    product_id: Optional[int] = Field(
        None,
        description="ID do produto existente no catálogo. Se nulo, product_data é obrigatório."
    )
    product_data: Optional[ProductCreateNested] = Field(
        None,
        description="Dados do novo produto a ser criado sob demanda caso product_id seja nulo."
    )
    price: Decimal = Field(..., gt=Decimal("0.00"), max_digits=10, decimal_places=2)
    stock_quantity: int = Field(..., ge=0, description="Saldo em estoque inicial")
    item_condition: ItemConditionEnum
    status: ListingStatusEnum = Field(default=ListingStatusEnum.DRAFT)

    @model_validator(mode="after")
    def validate_product_and_stock(self) -> "ListingAtomicCreateRequest":
        # Validação 1: Exigência mútua entre product_id e product_data
        if not self.product_id and not self.product_data:
            raise ValueError("Informe o 'product_id' de um produto existente ou os dados em 'product_data' para cadastro novo.")

        # Validação 2: Invariante RN-CAT-003 (Anúncio ativo exige estoque >= 1)
        if self.status == ListingStatusEnum.ACTIVE and self.stock_quantity <= 0:
            raise ValueError("Um anúncio não pode ser publicado com status ACTIVE se o estoque for menor ou igual a zero.")

        return self

class ListingStatusUpdateRequest(BaseModel):
    status: ListingStatusEnum = Field(
...,
        description="Novo status pretendido (ACTIVE ou PAUSED)"
    )

class ListingResponse(BaseModel):
    id: int
    product: ProductResponse
    user_id: int
    organization_id: Optional[int]
    price: Decimal
    stock_quantity: int
    item_condition: ItemConditionEnum
    status: ListingStatusEnum
    created_at: datetime

    class Config:
        from_attributes = True

# --- SCHEMAS DE CONSULTA & BUSCA COMBINADA ---
class ListingSearchFilters(BaseModel):
    vehicle_id: Optional[int] = Field(None, description="Filtro estrito de compatibilidade canônica")
    state: Optional[str] = Field(None, min_length=2, max_length=2, description="UF para busca geográfica")
    city: Optional[str] = Field(None, min_length=2, max_length=100)
    min_price: Optional[Decimal] = Field(None, ge=Decimal("0.00"))
    max_price: Optional[Decimal] = Field(None, ge=Decimal("0.00"))
    condition: Optional[ItemConditionEnum] = None
    page: int = Field(default=1, ge=1)
    size: int = Field(default=20, ge=1, le=100)
```

## 6. Domínio Pedidos, Itens & Concorrência (Módulo 3)

### 6.1. Catálogo de Endpoints RESTful

| **Método** | **URI** | **Autenticação** | **Headers Adicionais** | **Contexto / Papel** | **Descrição** | **Status Sucesso** | **Erros Mapeados** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `POST` | `/api/v1/orders` | Bearer JWT | `Idempotency-Key` (Opt) | Comprador | Cria pedido com lock pessimista | `201 Created` | `403 Autocompra`, `409 Conflito Estoque`, `422 Validação` |
| `GET` | `/api/v1/orders/{id}` | Bearer JWT | — | Comprador ou Vendedor | Detalha pedido e snapshot de preços | `200 OK` | `403 Forbidden`, `404 Not Found` |
| `GET` | `/api/v1/orders` | Bearer JWT | — | Autenticado | Histórico filtrado por perfil (`buyer` ou `seller`) | `200 OK` (Paginado) | `401 Unauthorized` |
| `POST` | `/api/v1/orders/{id}/confirm` | Bearer JWT | — | Vendedor da Org/Item | Aceita a negociação (`PENDING` ➔ `CONFIRMED`) | `200 OK` | `403 Forbidden`, `409 Estado Inválido` |
| `POST` | `/api/v1/orders/{id}/ready` | Bearer JWT | — | Vendedor da Org/Item | Separa item (`CONFIRMED` ➔ `READY_FOR_PICKUP`) | `200 OK` | `403 Forbidden`, `409 Estado Inválido` |
| `POST` | `/api/v1/orders/{id}/complete` | Bearer JWT | — | Comprador ou Vendedor | Confirma entrega física presencial (`COMPLETED`) | `200 OK` | `403 Forbidden`, `409 Estado Inválido` |
| `POST` | `/api/v1/orders/{id}/cancel` | Bearer JWT | — | Comprador ou Vendedor | Cancela pedido e estorna estoque ao anúncio | `200 OK` | `409 Se COMPLETED`, `422 Sem Motivo` |

### 6.2. Schemas Pydantic V2 de Entrada e Saída

```python
from datetime import datetime
from decimal import Decimal
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel, Field, model_validator

class OrderStatusEnum(str, Enum):
    PENDING = "PENDING"
    CONFIRMED = "CONFIRMED"
    READY_FOR_PICKUP = "READY_FOR_PICKUP"
    COMPLETED = "COMPLETED"
    CANCELLED = "CANCELLED"

# --- CRIAÇÃO DE PEDIDO (REQUEST) ---
class OrderItemCreateRequest(BaseModel):
    listing_id: int = Field(..., gt=0, description="ID do anúncio que se pretende comprar")
    quantity: int = Field(..., gt=0, description="Quantidade solicitada (mínimo 1 unidade)")

class OrderCreateRequest(BaseModel):
    """Payload de entrada para criação atômica de pedido."""
    items: List[OrderItemCreateRequest] = Field(
        ...,
        min_length=1,
        description="O pedido deve conter no mínimo 1 item (RN-ORD-007)"
    )

# --- TRANSIÇÃO E CANCELAMENTO ---
class OrderCancelRequest(BaseModel):
    cancellation_reason: str = Field(
        ...,
        min_length=5,
        max_length=255,
        description="Justificativa textual obrigatória para auditoria (RN-ORD-008)"
    )

# --- HISTÓRICO E DETALHAMENTO (RESPONSE) ---
class OrderItemResponse(BaseModel):
    id: int
    listing_id: int
    unit_price: Decimal = Field(..., description="Snapshot imutável congelado na compra (RN-ORD-002)")
    quantity: int
    subtotal: Decimal = Field(..., description="Calculado: unit_price * quantity")
    created_at: datetime

    class Config:
        from_attributes = True

class OrderResponse(BaseModel):
    id: int
    buyer_id: int
    seller_user_id: int
    organization_id: Optional[int] = None
    status: OrderStatusEnum
    total_amount: Decimal = Field(..., description="Somatório calculado no backend (RN-ORD-007)")
    cancellation_reason: Optional[str] = None
    items: List[OrderItemResponse]
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True

class OrderSummaryResponse(BaseModel):
    """Versão simplificada para listagens e históricos volumosos."""
    id: int
    seller_user_id: int
    organization_id: Optional[int]
    status: OrderStatusEnum
    total_amount: Decimal
    items_count: int
    created_at: datetime

    class Config:
        from_attributes = True