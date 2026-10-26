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
