# Deploy

**Regra de custo zero:** tudo cabe nas cotas gratuitas da assinatura *Azure for Students*.
Região `brazilsouth`. A política da assinatura só permite `brazilsouth`, `italynorth`, `chilecentral`,
`belgiumcentral` e `northcentralus` (o `eastus` é bloqueado).

## O que existe na Azure
| Recurso | Configuração |
| --- | --- |
| Resource group | `rg-goncadasvendas` |
| Log Analytics + Application Insights | retenção 30 dias, teto de 0,1 GB/dia |
| PostgreSQL Flexible Server | `B_Standard_B1ms`, 32 GB, versão 16, backup 7 dias, sem HA |
| Storage Account | Standard LRS, container `product-images` (leitura pública do blob) |
| Container Apps | Consumption, 0,5 vCPU / 1 GiB, 0 a 1 réplica, porta 3000 |

A imagem do app fica no **GHCR** (não usamos Azure Container Registry).

## Passo a passo da infraestrutura (Terraform)
Detalhes em `infra/README.md` no repositório.
1. `az login` e `az account show` (confirme *Azure for Students*).
2. Publicar a imagem no GHCR e deixar o pacote **público**.
3. `./infra/bootstrap-state.ps1` cria a Storage Account onde fica o state do Terraform.
4. `cd infra` e `terraform init -backend-config=backend.hcl`.
5. `terraform plan -var "subscription_id=<id>"` e conferir `13 to add`.
6. `terraform apply -var "subscription_id=<id>"`.
7. Abrir `<app_url>/api/health`; deve responder **200** com `{"status":"ok"}`.
8. Conferir o custo (Cost Management ou `az consumption usage list`); deve ficar zerado.

## Pipeline (GitHub Actions)
Arquivo: `.github/workflows/ci-cd.yml`.
- **Em todo PR e push na `main`:** instala → lint → testes (com cobertura) → SonarCloud.
- **Só na `main` (a fazer, issue #8):** build da imagem → push no GHCR (tag = SHA) →
  `az containerapp update --image` → teste rápido em `/api/health`.
- A `main` é protegida: PR obrigatório e CI verde.

## Segredos
Nenhum segredo vai para o git. Banco, `NEXTAUTH_SECRET` e connection strings ficam como segredos do
Container App; o pipeline usa GitHub Secrets (`SONAR_TOKEN` e, no deploy, as credenciais OIDC do Azure).

## Para saber
- Com 0 réplicas, a primeira visita depois de um tempo parado demora alguns segundos.
- O plano gratuito do PostgreSQL vale por 12 meses.
- O state do Terraform fica numa Storage Account privada, nunca no git.
