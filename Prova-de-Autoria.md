# Prova de autoria — roteiro de estudo

As 25 perguntas do [guia oficial](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/guia-prova-de-autoria.md),
cada uma com a resposta curta e o arquivo onde mostrar. Os números de linha são aproximados (o código muda).
Regra: responder **abrindo o código**, sem busca global. Onde a funcionalidade ainda não existe, está dito.

Base: https://github.com/leoraye2004/Goncadasvendas/blob/main/

## Arquitetura e decisões
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 1 | Navegador → página/route handler (`app/`, fino) → `services/` (regra) → `repositories/` (único que usa Prisma) → PostgreSQL. Cadastro: `CadastroForm` faz `fetch` em `/api/cadastro` → `auth-service.register` → `user-repository.create`. | [Arquitetura](Arquitetura), `app/api/cadastro/route.ts`, `services/auth-service.ts` (~36) |
| 2 | Next.js + TypeScript (tipos, App Router, um deploy só), Prisma + PostgreSQL (relacional, migrations), Azure Container Apps (cota gratuita). Descartado: PHP+MySQL (sem testes e camadas), Vercel/Render (proibidos). | [Decisões](Decisoes) (ADR-001, 002, 003) |
| 3 | `instrumentation.ts` roda ao iniciar o servidor e liga o Application Insights se houver a connection string. No container, o `CMD` aplica as migrations e sobe `server.js`. | `instrumentation.ts`, `lib/observability.ts`, `Dockerfile` (~48) |

## Configuração e ambiente
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 4 | `prisma/schema.prisma` lê `DATABASE_URL`; `lib/prisma.ts` cria o client. Local: Postgres no Docker. Produção: Postgres Flexible Server com SSL (`sslmode=require`), URL montada pelo Terraform e guardada como segredo do Container App. | `prisma/schema.prisma`, `lib/prisma.ts`, `infra/app.tf` |
| 5 | `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL` (obrigatórias); `APPLICATIONINSIGHTS_CONNECTION_STRING`, `AZURE_STORAGE_CONNECTION_STRING`, `SEED_*` (opcionais). Em produção ficam como segredos do Container App. | `.env.example`, `infra/app.tf` |
| 6 | Clonar, `docker run` do Postgres, copiar `.env.example` para `.env`, `npm install`, `npx prisma migrate dev`, `npm run seed`, `npm run dev`. | `README.md` |

## Dados
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 7 | User, Product, ProductImage, CartItem, Favorite, Address, Order, OrderItem. User 1:N com carrinho, favoritos, endereços e pedidos; Order 1:N com OrderItem. | `prisma/schema.prisma`, [Arquitetura](Arquitetura) (ER) |
| 8 | Só existe a `init`: cria todas as tabelas, enums (`Role`, `OrderStatus`) e as chaves únicas (e-mail, CPF). | `prisma/migrations/*_init/migration.sql` |
| 9 | O `userId` vem da sessão no servidor (`currentActor`), nunca do corpo da requisição. No carrinho e nos endereços, o `cart-service`/`address-service` passa `actor.id` ao repository e **todo** acesso filtra por ele: `updateMany`/`deleteMany` com `{ id, userId }` devolvem 0 quando o item é de outra pessoa, e o service responde 404. Pedidos (`order-service`) e favoritos (`favorite-service`, `deleteMany` com `{ userId, productId }`) seguem o mesmo padrão. **Sessão:** o callback `jwt` (`lib/auth.ts`) confere o usuário no banco a cada requisição (`authService.sessionUser`), então excluir (RN04) ou rebaixar vale na hora, sem esperar o token de 7 dias expirar. | `services/cart-service.ts`, `repositories/cart-repository.ts`, `repositories/address-repository.ts`, `repositories/order-repository.ts`, `repositories/favorite-repository.ts`, `tests/services/cart-service.test.ts` |

## Autenticação e segurança
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 10 | NextAuth com Credentials e **JWT**. `authorize` chama `authService.authenticate`; os callbacks `jwt` e `session` guardam `id` e `role`. Expira em **7 dias** (`maxAge`). | `lib/auth.ts` (~18 a ~50) |
| 11 | `middleware.ts`: sem login vai para `/login` (RN01); `/admin` exige `role === "ADMIN"` (RN05). O `product-service` também confere o papel `ADMIN` e as rotas `/api/admin/**` exigem sessão (não depende só do middleware). O carrinho, por sua vez, recusa visitante no service (`UNAUTHENTICATED`, RN01). | `middleware.ts`, `services/product-service.ts`, `services/cart-service.ts` |
| 12 | Senha com **bcrypt custo 10**; nunca se guarda a senha. Na troca de senha (`profile-service`) a senha atual é conferida com bcrypt antes de gravar o hash da nova. SQL injection: o Prisma parametriza as consultas. XSS: o React escapa o texto. | `services/auth-service.ts` (~50), `services/profile-service.ts`, `repositories/` |

## Regras de negócio e fluxo
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 13 | Cadastro (UC01, RN06): valida com Zod, recusa e-mail ou CPF repetido, gera o hash, e trata a corrida de dois cadastros simultâneos pelo erro `P2002` do banco. Login: mesma mensagem para e-mail inexistente e senha errada, com **tempo igual** (compara contra hash descartável). | `services/auth-service.ts` |
| 14 | Valida **no servidor** (Zod em `lib/validation/user.ts`, é a que vale) e o formulário mostra o erro. O CPF tem checagem dos dígitos verificadores. | `lib/validation/user.ts`, `components/FormError.tsx` |
| 15 | O service devolve resultado tipado (`ok: false` com `code`); a rota traduz em status HTTP (400 dado inválido, 409 e-mail ou CPF repetido, 201 sucesso). Em produção: Application Insights captura exceções e logs; `/api/health` mostra app e banco. Hoje não há log estruturado (melhora na #19). | `app/api/cadastro/route.ts`, `lib/observability.ts`, `app/api/health/route.ts` |

## Integrações
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 16 | O formulário chama `fetch("/api/cadastro")` e trata o JSON; o login usa `signIn("credentials")` do NextAuth. | `components/CadastroForm.tsx` (~22), `components/LoginForm.tsx` |
| 17 | Application Insights (opcional: se faltar ou falhar, o app segue sem monitoramento) e Azure Blob (imagens, entra na #10). O banco fora do ar vira 503 no health, sem vazar o erro. | `lib/observability.ts`, `services/health-service.ts` |

## Testes e qualidade
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 18 | `npm test` roda backend (services, repositories, lib; mínimo 75%) e frontend (components; mínimo 25%). Relatório: `coverage/backend/lcov-report/index.html` (abrir no navegador) e `coverage/*/lcov.info`, que o Sonar lê. | `vitest.*.config.ts`, `tests/` |
| 19 | Exemplo (ensaiado): em `lib/validation/user.ts` (~36) trocar `.min(8` por `.min(10` e rodar `npm run test:backend`; **9 testes falham** (a senha válida dos testes tem 9 caracteres) em `auth-service.test.ts` e `validation/user.test.ts`. Voltar com `git checkout lib/validation/user.ts`. **Cuidado:** com `.min(6` nada falha, porque o teste de senha curta usa `"curta"` (5 letras): é uma brecha de borda, e dá para dizer isso ao professor. | `tests/lib/validation/`, `tests/services/auth-service.test.ts` |

## CI/CD e deploy
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 20 | Hoje o CI roda em PR e push. Já há o gatilho `workflow_dispatch` (aba Actions → Run workflow). Para tirar o automático, remover `push` e `pull_request` do `on:`. | `.github/workflows/ci-cd.yml` (topo) |
| 21 | Ordem: qualidade (lint, testes, Sonar) → imagem Docker → deploy. Se um passo falha, os seguintes não rodam e a `main` protegida bloqueia o merge. | `.github/workflows/ci-cd.yml` |
| 22 | Azure Container Apps (brazilsouth). Deploy: o job troca a imagem para a do SHA e confere `/api/health`. **Rollback:** `az containerapp update -g rg-goncadasvendas -n ca-goncadasvendas --image ghcr.io/leoraye2004/goncadasvendas:<SHA anterior>` (todas as imagens ficam no GHCR). Atenção: as migrations do banco **não** voltam sozinhas. | [Deploy](Deploy) |

## Processo e histórico
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 23 | Escolher um PR e contar: o que mudou, por quê, como foi testado. Bom exemplo: #31 (correções do Sonar) ou #35 (deploy por OIDC). | `git log`, PRs fechados |
| 24 | Candidato: o **tempo de resposta que denunciava e-mails cadastrados** (a resposta rápida revelava que o e-mail não existia). Correção: comparar a senha com um hash descartável de mesmo custo. Depois o Sonar apontou o hash fixo no código, e o hash passou a ser gerado ao iniciar. | `services/auth-service.ts` (~12 e ~58) |

## Mudança ao vivo
| # | Resposta curta | Onde mostrar |
| --- | --- | --- |
| 25 | Exemplo: campo `phone` no usuário. Camadas: (1) `schema.prisma` e `npx prisma migrate dev`; (2) `lib/validation/user.ts` (Zod); (3) `repositories/user-repository.ts`; (4) `services/auth-service.ts` se houver regra; (5) `components/CadastroForm.tsx`; (6) testes. **Ensaiar com cronômetro.** | todas as camadas |

## Checklist final
- [ ] Rodar o projeto do zero na minha máquina (README).
- [ ] `npm test` e abrir o relatório de cobertura.
- [ ] Ensaiar #19 e #25.
- [ ] Saber explicar cada dependência do `package.json`.
- [ ] Saber explicar o trecho gerado com IA tão bem quanto o que escrevi.

---

# Checklist antes da prova — como cumprir cada item

## 1. Responder navegando no meu próprio código (sem busca global da IDE)
Decore o **mapa**, não os arquivos. Pergunta de regra → `services/`; de banco → `repositories/` e
`prisma/schema.prisma`; de validação → `lib/validation/`; de tela → `components/` e `app/`; de rota → `app/api/`.

| Se perguntarem sobre… | Abra… |
| --- | --- |
| Login, sessão, papel | `lib/auth.ts`, `services/auth-service.ts`, `middleware.ts` |
| Cadastro, CPF, e-mail único (RN06) | `lib/validation/user.ts`, `services/auth-service.ts` |
| Carrinho (RN01, RN02) | `services/cart-service.ts`, `repositories/cart-repository.ts` |
| Preço congelado, pedido | `services/order-service.ts` (copia o preço para `unitPrice`), `repositories/order-repository.ts` (`$transaction`) |
| Produto só com preço > 0 (RN03) | `services/catalog-service.ts`, `repositories/product-repository.ts` |
| Excluir usuário sem apagar pedidos (RN04) | `services/user-service.ts`, `repositories/user-repository.ts` (`softDelete`) |
| Só ADMIN em `/admin` (RN05) | `middleware.ts` e o `Actor` nos services admin |
| Imagens | `services/product-service.ts`, `lib/blob-storage.ts` |
| Deploy e CI | `.github/workflows/ci-cd.yml`, `Dockerfile`, `infra/` |

Treino: peça a alguém (ou a si mesmo) uma pergunta aleatória das 25 e abra o arquivo em menos de 20 segundos.

## 2. O projeto roda na minha máquina e sei explicar cada passo
1. `git clone` e `npm install` (instala as dependências do `package.json`).
2. `docker run … postgres:16` (banco local; sem ele o Prisma não conecta).
3. `.env` copiado de `.env.example` (`DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`).
4. `npx prisma migrate deploy` cria as tabelas a partir de `prisma/migrations/`.
5. `npm run seed` cria admin, cliente e produtos (senhas via `SEED_*`).
6. `npm run dev` sobe em http://localhost:3000.
Ensaie do zero uma vez, cronometrando.

## 3. Cada dependência relevante e por que está ali
**Produção:** `next` (framework: páginas, rotas `/api`, build `standalone`) · `react` e `react-dom` (interface) ·
`next-auth` (login por credenciais, sessão JWT) · `bcryptjs` (hash de senha; versão em JavaScript puro, sem
compilar código nativo) · `@prisma/client` (acesso ao banco, gerado do schema) · `zod` (validação de entrada no
servidor) · `@azure/storage-blob` (upload de imagens no Azure Blob) · `@azure/monitor-opentelemetry`
(Application Insights; carregado fora do bundle em `next.config.ts`).

**Desenvolvimento:** `prisma` (CLI: migrations e `generate`) · `typescript` e `@types/*` (tipos) · `tailwindcss` e
`@tailwindcss/postcss` (estilos) · `eslint` e `eslint-config-next` (lint) · `vitest` e `@vitest/coverage-v8`
(testes e cobertura) · `vitest-mock-extended` (mocks tipados de repositories e Prisma) ·
`@testing-library/react`, `@testing-library/dom` e `jsdom` (testar componentes num "navegador de mentira") ·
`tsx` (roda o `prisma/seed.ts` em TypeScript).

## 4. Trecho gerado com apoio de IA: explicar tão bem quanto o que escrevi
Este projeto foi feito com apoio de IA, então o professor vai perguntar. Regra: **não mostre nada que você não
consiga explicar linha a linha.** Estude estes arquivos (são os que mais rendem pergunta), lendo cada função e
respondendo "o que entra, o que sai, o que acontece se der erro":
`services/auth-service.ts`, `lib/auth.ts`, `middleware.ts`, `services/cart-service.ts`,
`services/order-service.ts` e `repositories/order-repository.ts` (preço congelado e transação) e `lib/validation/user.ts`.
Se não souber algo, diga "aqui eu usei apoio de IA e entendi assim…" e explique com as suas palavras. É melhor
do que inventar.

## 5. Pequena alteração ao vivo e rodar os testes
Ensaiados:
- **Mudar uma regra:** `lib/validation/user.ts` `.min(8` → `.min(10`, `npm run test:backend`, ver 9 falhas,
  explicar por quê, `git checkout lib/validation/user.ts`, rodar de novo e ver passar (ver #19).
- **Novo campo (#25):** `prisma/schema.prisma` → `npx prisma migrate dev --name phone` →
  `lib/validation/user.ts` → `repositories/user-repository.ts` → `services/auth-service.ts` →
  `components/CadastroForm.tsx` → teste. Ensaie com cronômetro e saiba voltar (`git checkout`).
- **TDD ao vivo:** escreva primeiro um teste que falha (ex.: senha de 7 caracteres deve ser rejeitada), veja
  vermelho, depois corrija e veja verde.

## 6. Cobertura (≥ 75% backend, ≥ 25% frontend) e sei gerar o relatório
```
npm run test:backend      # backend: hoje ~99,8%
npm run test:frontend     # frontend: hoje ~98%
```
Abra `coverage/backend/lcov-report/index.html` no navegador. O Sonar lê `coverage/*/lcov.info`. As metas e o
`thresholds` estão em `vitest.backend.config.ts` e `vitest.frontend.config.ts`; o CI reprova se ficar abaixo.
