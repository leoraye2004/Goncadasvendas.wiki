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
1. `az login --tenant <tenant da Católica>` e `az account show` (confirme *Azure for Students*). Para criar recursos o tenant exige MFA: use o `--claims-challenge` descrito em `infra/README.md`.
2. A imagem vem do GHCR e é publicada pelo pipeline a cada merge na `main`. O pacote já é público (herda do repositório público).
3. `./infra/bootstrap-state.ps1` cria a Storage Account onde fica o state do Terraform.
4. `cd infra` e `terraform init -backend-config=backend.hcl`.
5. `terraform plan -var "subscription_id=<id>"` e conferir `13 to add`.
6. `terraform apply -var "subscription_id=<id>"`.
7. Abrir `<app_url>/api/health`; deve responder **200** com `{"status":"ok"}`.
8. Conferir o custo (Cost Management ou `az consumption usage list`); deve ficar zerado.

## Pipeline (GitHub Actions)
Arquivo: `.github/workflows/ci-cd.yml`. Três jobs:
1. **Lint, testes e SonarCloud** (em todo PR e push na `main`): instala, roda lint, testes com cobertura e o scan.
2. **Imagem Docker (GHCR)** (depende do 1): em PR só constrói a imagem; na `main` também publica em
   `ghcr.io/leoraye2004/goncadasvendas` com as tags do SHA e `latest`.
3. **Deploy no Azure** (só na `main`, depende do 2): entra no Azure por OIDC, roda
   `az containerapp update --image <SHA>` e chama `/api/health` (até 20 tentativas) até dar 200.

A `main` é protegida: PR obrigatório e os checks do job 1 e do job 2 precisam estar verdes.

## Login do pipeline no Azure (OIDC)
Sem senha guardada. O app registration `gh-goncadasvendas-deploy` tem uma credencial federada que só vale para
`repo:leoraye2004/Goncadasvendas:ref:refs/heads/main` e o papel *Contributor* só no grupo `rg-goncadasvendas`.
Secrets no GitHub: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (identificadores, não senhas).
Como foi criado: `infra/README.md`, seção "Deploy automático".

## Pegadinhas já encontradas
- A Azure da Católica exige **MFA** para criar recursos: use `az login --claims-challenge ...` (ver `infra/README.md`).
- Registre os 5 provedores antes do `apply` (sem `Microsoft.Insights` ele para no Application Insights).
- O Terraform ignora a troca de imagem (`ignore_changes`); quem troca é o pipeline.

## Segredos
Nenhum segredo vai para o git. Banco, `NEXTAUTH_SECRET` e connection strings ficam como segredos do
Container App; o pipeline usa GitHub Secrets (`SONAR_TOKEN` e, no deploy, as credenciais OIDC do Azure).

## Para saber
- Com 0 réplicas, a primeira visita depois de um tempo parado demora alguns segundos.
- O plano gratuito do PostgreSQL vale por 12 meses.
- O state do Terraform fica numa Storage Account privada, nunca no git.
