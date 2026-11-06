# Testes e Qualidade

## Como rodar
```bash
npm ci
npm run lint
npm test                 # backend + frontend
npm run test:backend     # services/, repositories/, lib/  -> coverage/backend/lcov.info
npm run test:frontend    # components/ (jsdom)              -> coverage/frontend/lcov.info
```

## Regras
- **TDD:** o teste do service é escrito antes da implementação.
- **Cobertura mínima:** backend (`services/`, `repositories/`, `lib/`) **75%** de linhas; frontend
  (`components/`) **25%**. Os limites ficam em `vitest.backend.config.ts` e `vitest.frontend.config.ts`
  e **nunca** são baixados para passar o CI.
- Repositories são testados com o Prisma falso (`vitest-mock-extended`); services, com repositories falsos.
- Ferramentas: Vitest, `@vitest/coverage-v8`, Testing Library e jsdom.

## O que já é testado
- Cadastro: sucesso, e-mail duplicado, CPF duplicado, CPF inválido, senha fora do tamanho.
- Login: senha errada, e-mail inexistente (mesma resposta e mesmo tempo, com hash descartável),
  usuário excluído (`deletedAt`).
- Health check: banco no ar, banco fora, banco lento (limite de 3 s) e sem vazar texto do erro.
- Validação de CPF e do cadastro (Zod).

## SonarCloud
- Organização `leoraye2004`, projeto `leoraye2004_Goncadasvendas`.
- Painel: https://sonarcloud.io/project/overview?id=leoraye2004_Goncadasvendas
- O CI envia os dois `lcov.info` e espera o **Quality Gate** (`sonar.qualitygate.wait=true`).
- Fora da cobertura: `infra/`, `prisma/migrations/` e `**/*.config.*`.
- O PR só é mesclado com CI verde e Quality Gate aprovado.

## CI
`.github/workflows/ci-cd.yml` roda lint, testes e scan em todo PR e push na `main`.
Se o `SONAR_TOKEN` não estiver configurado, o passo do Sonar avisa em amarelo em vez de falhar.

## Feedbacks de UX (#21)
- `tests/components/toast.test.tsx`: o provider (aparece, some sozinho, fechar, erro com `role="alert"`).
- `tests/components/toast-actions.test.tsx` e `toast-forms.test.tsx`: cada ação (carrinho, checkout, favoritos,
  endereços, conta, login/cadastro, admin) chama o aviso certo no sucesso e no erro.
- `tests/components/error-page.test.tsx`: a tela "Algo deu errado" não mostra detalhe técnico e tenta de novo.
