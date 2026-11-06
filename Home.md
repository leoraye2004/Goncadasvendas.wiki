# GoncadasVendas

Plataforma web de gestão de vendas para pequenos comércios. Projeto de Portfólio da Católica SC
(linha Web Apps), de Leonardo Raye de Aguiar. Entrega final: **30/11/2026**.

## O problema
Pequenos comerciantes de Joinville/SC controlam vendas por WhatsApp, caderno e planilha. Isso perde
informação de clientes, não deixa histórico de pedidos e dificulta o controle do que se vende.
O GoncadasVendas oferece catálogo, carrinho, pedidos e painel administrativo, direto no navegador,
sem instalar nada e sem custo de licença.

## Páginas desta Wiki
| Página | O que tem |
| --- | --- |
| [Requisitos](Requisitos) | RF, RNF e regras de negócio (RN) da RFC |
| [User Stories](User-Stories) | Os casos de uso UC01–UC10 em formato "Como… quero… para…" |
| [Arquitetura](Arquitetura) | Diagramas C4 (níveis 1 a 3) e camadas do código |
| [Deploy](Deploy) | Como subir a infraestrutura (Terraform) e como o pipeline publica |
| [Testes e Qualidade](Testes-e-Qualidade) | Como rodar os testes, cobertura mínima e SonarCloud |
| [Prova de autoria](Prova-de-Autoria) | As 25 perguntas do guia, com resposta curta e o arquivo para mostrar |
| [Decisões](Decisoes) | ADR-001 PHP→Next.js, ADR-002 Azure Container Apps, ADR-003 imagens no Blob |

## Progresso
| Caso de uso | Situação |
| --- | --- |
| UC01 cadastro, UC02 login | Pronto |
| UC03 produtos (admin, várias imagens no Blob) | Pronto (#10) |
| UC04 catálogo com filtro por categoria | Pronto (#11) |
| UC05 carrinho persistido | Pronto (#12) |
| UC08 endereços (com busca de CEP) | Pronto (#13) |
| UC06 finalizar pedido | Pronto (#14) |
| UC07 favoritos | Pronto (#15) |
| UC09 usuários (admin) | Pronto (#16) |
| UC10 pedidos (admin) | Pronto (#17) |
| RF10 perfil e troca de senha | Pronto (#18) |
| Feedbacks de UX (avisos, estados vazios, tela de erro) | Pronto (#21, PR #51) |

## Links
- Código: https://github.com/leoraye2004/Goncadasvendas
- Qualidade (SonarCloud): https://sonarcloud.io/project/overview?id=leoraye2004_Goncadasvendas
- Plano de entrega: `docs/PLANO.md` no repositório
- RFC: `docs/NP2_GoncadasVendas_Leonardo.docx` no repositório

## Stack
Next.js 16 (App Router) + TypeScript + Tailwind 4 · NextAuth v4 · Prisma + PostgreSQL ·
Zod · Vitest · Docker · Terraform · GitHub Actions · SonarCloud · Azure Container Apps.

## Os 3 fluxos principais
1. Cadastro → login → perfil.
2. Catálogo → carrinho → endereço → pedido confirmado.
3. Admin: cadastrar produto com imagem → ver pedidos → gerenciar usuários.

## Fora do escopo desta versão
Pagamento, IA, avaliações, cupons, notificações, multi-vendedor e API pública.
