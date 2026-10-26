# Arquitetura

O diagrama da RFC descrevia a versão em PHP. Esta página descreve a versão **Next.js** (ver
[Decisões](Decisoes), ADR-001). Os diagramas são Mermaid e aparecem direto na Wiki.

## C4 nível 1 — Contexto
```mermaid
flowchart LR
  cliente["Cliente<br/>navega, compra, favorita"]
  admin["Administrador<br/>produtos, pedidos, usuários"]
  sistema["GoncadasVendas<br/>plataforma web de vendas"]
  azure["Azure Monitor<br/>Application Insights"]
  cliente -->|HTTPS pelo navegador| sistema
  admin -->|HTTPS pelo navegador| sistema
  sistema -->|telemetria| azure
```

## C4 nível 2 — Contêineres
```mermaid
flowchart TB
  nav["Navegador"]
  subgraph aca["Azure Container Apps (imagem Docker do GHCR)"]
    app["Aplicação Next.js 16<br/>páginas + route handlers + services"]
  end
  pg[("PostgreSQL Flexible Server<br/>usuários, produtos, carrinho, pedidos")]
  blob[("Azure Blob Storage<br/>container product-images")]
  ai["Application Insights"]
  nav -->|HTTPS| app
  app -->|Prisma, SSL| pg
  app -->|upload de imagens| blob
  nav -->|lê imagens públicas| blob
  app -->|OpenTelemetry| ai
```

## C4 nível 3 — Componentes da aplicação
```mermaid
flowchart TB
  subgraph app["app/ (finas: recebem entrada e devolvem resposta)"]
    paginas["Páginas e route handlers<br/>/login /cadastro /api/health ..."]
  end
  subgraph comp["components/"]
    ui["Formulários e UI reutilizável"]
  end
  subgraph svc["services/ (regras de negócio RN01–RN06)"]
    auth["auth-service"]
    health["health-service"]
  end
  subgraph repo["repositories/ (único lugar com Prisma)"]
    urepo["user-repository"]
    hrepo["health-repository"]
  end
  subgraph lib["lib/"]
    libs["auth (NextAuth), prisma, validação Zod, observability"]
  end
  paginas --> ui
  paginas --> auth
  paginas --> health
  auth --> urepo
  health --> hrepo
  auth --> libs
  urepo --> db[("PostgreSQL")]
  hrepo --> db
```

## Regras das camadas
- `app/` e `services/` **nunca** importam o Prisma; só `repositories/` usa.
- Os services recebem os repositories por injeção, então os testes usam repositories falsos.
- Toda a lógica de negócio fica em `services/`.

## Modelo de dados (versão Next.js)
```mermaid
erDiagram
  User ||--o{ CartItem : tem
  User ||--o{ Favorite : tem
  User ||--o{ Address : tem
  User ||--o{ Order : faz
  Product ||--o{ ProductImage : tem
  Product ||--o{ CartItem : em
  Product ||--o{ Favorite : em
  Order ||--o{ OrderItem : contem
  Product ||--o{ OrderItem : em
```
Diferenças em relação ao banco do PHP: imagens viram URL no Blob (não mais base64), favoritos têm
chave própria e o pedido guarda o preço de cada item (`unitPrice`) e uma cópia do endereço.
