# AssetLog

Aplicação interna de gestão de material de IT. Permite registar o inventário de equipamentos, receber pedidos de material dos colaboradores, aprová-los ou rejeitá-los, acompanhar a entrega e a devolução, e notificar os intervenientes em cada mudança de estado.

Este repositório contém apenas a **API REST** (backend).

## Stack

| | |
|---|---|
| Framework | ASP.NET Core / .NET 10 |
| Base de dados | MySQL, via Entity Framework Core 9 + Pomelo |
| Autenticação | JWT Bearer |
| Passwords | BCrypt |
| Documentação da API | Swagger (só em `Development`) |

## Como correr

**Requisitos:** .NET 10 SDK, MySQL a correr em `localhost:3306` e a ferramenta `dotnet-ef` (`dotnet tool install --global dotnet-ef`).

1. Confirma a connection string em `AssetLog.Api/appsettings.Development.json` (por omissão: base de dados `assetlog_db`, utilizador `root`).
2. Aplica as migrações e arranca a API:

   ```bash
   cd AssetLog.Api
   dotnet ef database update
   dotnet run
   ```

3. Abre o Swagger em `http://localhost:5190/swagger` (ou `https://localhost:7041/swagger` com o perfil `https`).

Ao arrancar, a API cria utilizadores de teste se ainda não existirem.

### Utilizadores de teste

| Email | Perfil | Departamento |
|---|---|---|
| `admin@example.com` | MANAGER | IT |
| `beatriz_neves@natixis.com` | MANAGER | IT |
| `ricardo_fernandes@natixis.com` | EMPLOYEE | HR |
| `joana_araujo@natixis.com` | EMPLOYEE | IT |
| `francisca_andrade@natixis.com` | TRAINEE | DEV |

### Autenticação

1. Faz login em `POST /api/auth/login` com `email` e `password`.
2. Copia o `token` da resposta.
3. No Swagger, clica em **Authorize** e cola o token **sem** o prefixo `Bearer`.

Perfis: `MANAGER`, `EMPLOYEE` e `TRAINEE`. A política `ItManager` exige o perfil `MANAGER` no departamento `IT`.

## Estrutura

```
AssetLog.Api/
├── Program.cs        # DI, JWT, políticas, Swagger e seed
├── Controllers/      # Rotas HTTP
├── Services/         # Lógica de negócio
├── Repositories/     # Acesso a dados (EF Core)
├── Models/           # Entidades e enums
├── DTOs/             # Objetos de entrada/saída
├── Data/             # AppDbContext
└── Migrations/       # Migrações EF Core
```

Fluxo: `Controller → Service → Repository → AppDbContext → MySQL`.

## Endpoints

| Área | Rota base | O que faz |
|---|---|---|
| Auth | `/api/auth` | Login (`POST /login`) e dados do utilizador autenticado (`GET /me`) |
| Utilizadores | `/api/users` | CRUD de utilizadores (só `MANAGER`), perfil próprio (`/me`) e material em posse (`/me/material-em-posse`) |
| Equipamentos | `/api/equipment` | Criar, listar, consultar e atualizar equipamentos; ativar/desativar (só `ItManager`) |
| Pedidos | `/api/order` | Criar pedidos, consultar por utilizador, aprovador ou estado, mudar o estado e a data de entrega prevista |
| Notificações | `/api/order/notification` | Listar notificações do utilizador (filtro `isRead`) e marcá-las como lidas |
| Tracking | `/api/tracking` | Histórico de mudanças de estado, no total ou por pedido |

A lista detalhada, com permissões e códigos de resposta, está na secção 5 de [DOCUMENTACAO.md](DOCUMENTACAO.md).

## Ciclo de vida de um pedido

```
OPENED ─► PENDING ─► APPROVED ─► ONGOING ─► RETURNED ─► CLOSED
   │         │          │                       └─► RETURNREJECTED
   └─────────┴─► REJECTED  └─► BLOCKED (stock insuficiente)
```

- As transições são feitas pela equipa de IT (`MANAGER` ou `EMPLOYEE` do departamento IT). O primeiro a atuar sobre o pedido fica como aprovador, e a partir daí só ele o pode alterar.
- O stock é descontado na aprovação. Se não houver stock suficiente, o pedido fica `BLOCKED`. O stock é reposto quando o pedido fecha antes da entrega ou quando a devolução é aceite.
- Pedidos em `OPENED`, `PENDING` ou `BLOCKED` podem ser cancelados (`CLOSED`) pelo requisitante.
- `CLOSED`, `REJECTED` e `RETURNREJECTED` são estados finais.
- Cada mudança de estado fica registada em Tracking e gera uma notificação para o requisitante.

As regras completas (quem pode mudar cada estado, efeitos no stock, notificações de stock mínimo) estão na secção 6 de [DOCUMENTACAO.md](DOCUMENTACAO.md).
