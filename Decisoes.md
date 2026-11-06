# Decisões de arquitetura (ADR)

## ADR-001 — Trocar PHP por Next.js
- **Status:** aceita.
- **Contexto:** a RFC descreve a primeira versão em PHP + MySQL + Bootstrap, sem testes, sem camada de
  repositório, com imagens em base64 no banco. O Portfólio exige testes com cobertura, camadas, CI/CD,
  observabilidade e deploy em nuvem.
- **Decisão:** reescrever em **Next.js (App Router) + TypeScript**, com NextAuth, Prisma e PostgreSQL,
  mantendo o mesmo escopo funcional (UC01–UC10, RN01–RN06).
- **Consequências:** o tipo forte e a separação `app → services → repositories` facilitam testar e manter.
  O custo é a reescrita e a perda da hospedagem compartilhada simples do PHP; a RFC (seção 5) ainda
  descreve o PHP e será atualizada na issue de documentação final.

## ADR-002 — Azure Container Apps
- **Status:** aceita.
- **Contexto:** o app precisa rodar em nuvem Azure, em container, com custo zero na assinatura de estudante.
- **Decisão:** **Azure Container Apps** no plano Consumption, mínimo 0 e máximo 1 réplica, com a imagem
  vinda do GHCR. Infraestrutura toda em Terraform.
- **Alternativas descartadas:** App Service pago, máquinas virtuais, Azure Container Registry (tem custo)
  e plataformas fora da Azure (Vercel, Render, etc. são proibidas pelo projeto).
- **Consequências:** custo dentro da cota gratuita; em troca, a primeira visita após ficar parado é lenta
  (cold start) e só há uma réplica.

## ADR-003 — Imagens no Azure Blob Storage
- **Status:** aceita.
- **Contexto:** a RFC (seção 5.6) aponta o base64 em `LONGTEXT` como limitação de desempenho.
- **Decisão:** guardar as imagens no **Azure Blob Storage** (container `product-images`, leitura pública
  do blob) e salvar só a URL em `ProductImage.url`. Nunca base64 no banco.
- **Consequências:** o banco fica leve e o navegador baixa as imagens direto do Blob. O upload exige a
  connection string da Storage Account, guardada como segredo.

## ADR-004 — Sessão revalidada no banco a cada requisição
- **Status:** aceita (#16).
- **Contexto:** o login é um token JWT de 7 dias que, sozinho, não sabe se o usuário foi excluído (RN04) ou
  rebaixado. Sem checar, um admin rebaixado continuaria administrando (RN05) até o token expirar.
- **Decisão:** o callback `jwt` (`lib/auth.ts`) chama `authService.sessionUser(id)` em toda requisição com
  sessão. O papel vale o do banco; usuário excluído fica com `id` vazio e `currentActor` trata como sem login.
- **Consequências:** uma consulta por chave primária por requisição. O middleware só lê o cookie, então quem
  foi promovido só ganha o `/admin` ao entrar de novo; rebaixar e excluir valem na hora.

## ADR-005 — Transições de status do pedido
- **Status:** aceita (#17).
- **Contexto:** a RFC lista os status (Pendente, Confirmado, Enviado, Entregue, Cancelado), mas não diz quais
  mudanças são permitidas.
- **Decisão:** caminho único Pendente → Confirmado → Enviado → Entregue, com cancelamento até o envio;
  Entregue e Cancelado são finais (`lib/order-status.ts`). A mudança usa `updateMany` com o status de origem
  na condição, então dois admins não se atropelam.
- **Consequências:** não dá para "desfazer" um status; um erro do admin exige novo pedido. É o mais simples
  que atende o fluxo da loja.

## ADR-006 — Avisos (toasts) no layout, sem tela de carregamento global
- **Status:** aceita (#21).
- **Contexto:** a issue pede loading e aviso de sucesso/erro nas ações principais. Antes, três botões usavam o
  `alert()` do navegador, que trava a tela e não combina com o resto.
- **Decisão:** um `ToastProvider` simples (`components/ToastProvider.tsx`) no layout raiz; cada componente chama
  `useToast().success/error`. Como o provider fica no layout, o aviso continua na tela mesmo quando a ação troca
  de página (ex.: confirmar pedido). Fora do provider o hook não faz nada, então os componentes seguem funcionando
  em testes. O erro continua também no texto do formulário (acessibilidade).
- **Alternativa recusada:** `app/loading.tsx` global. Em teste manual ele atrasou a hidratação das páginas (os
  botões do carrinho ficaram sem resposta), então o "carregando" fica nos próprios botões ("Salvando...").
- **Consequências:** nenhuma biblioteca nova; o aviso some sozinho (4 s sucesso, 6 s erro) e tem botão de fechar.
