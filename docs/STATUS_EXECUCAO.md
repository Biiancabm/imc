# Status da preparação — Tutorial 2

## Implementado no projeto

- Extraída a regra de cálculo e classificação para `src/imc.js`.
- Criado o serviço compartilhado `src/handle-imc.js`.
- Criado o endpoint HTTP `api/imc.js`.
- Criado o adaptador Vite em `vite.config.js` para testar `/api/imc` localmente.
- Atualizada somente a função `calculate` e removida a classificação duplicada em `src/main.jsx`; login, histórico, Supabase, checkout e sincronização Stripe foram preservados.
- Criados testes unitários, de integração HTTP, funcionais e E2E.
- Criadas as configurações do Playwright e CI do GitHub Actions; o workflow de CD está salvo como modelo `.github/workflows/deploy.yml.example` para ser ativado somente após cadastrar os secrets da Vercel.
- Configurado `vercel.json` para impedir deploy automático pelo Git e manter o rewrite da SPA.
- Atualizado `.gitignore` para ignorar segredos, artefatos e relatórios de teste.

## Verificações executadas neste ambiente

- `node --test tests/unit/imc.test.js`: 21/21 aprovados.
- `node --test tests/integration/api.test.js`: 4/4 aprovados.

## Pendências que exigem o ambiente/contas da equipe

1. Executar `npm install` na pasta do projeto para atualizar `package-lock.json` com `@playwright/test`. A rede deste ambiente não conseguiu acessar `registry.npmjs.org`; por isso não foi possível regenerar o lock nem instalar Vite/Playwright aqui.
2. Executar `npx playwright install chromium` e os testes funcionais/E2E.
3. Executar `npm run build` depois de instalar dependências.
4. Fazer commit, push e PR no repositório GitHub existente.
5. Configurar Ruleset `Proteger main`, com PR obrigatório, zero aprovações e check obrigatório `qualidade`.
6. Configurar os secrets `VERCEL_TOKEN`, `VERCEL_ORG_ID` e `VERCEL_PROJECT_ID` no repositório.
7. Depois dos secrets e da validação de projeto, renomear `.github/workflows/deploy.yml.example` para `.github/workflows/deploy.yml` e enviar pela branch/PR de configuração do deploy.
8. Confirmar as nove variáveis de produção já existentes na Vercel e o domínio/integrações do Tutorial 1.
9. Confirmar que o Git deployment automático da Vercel está desativado antes de ativar o CD.
10. Demonstrar o incidente em branch/PR separado, sem publicar o defeito; corrigir, passar CI e só então fazer merge.
11. Validar login Google, gravação do histórico Supabase e assinatura Stripe em ambiente de teste autorizado. Esses fluxos não são cobertos pelos testes automatizados deste tutorial.

**Importante:** não execute novamente o SQL do Supabase, não crie outro projeto Stripe/Vercel e não adicione `.env.local`, tokens ou chaves ao Git.
