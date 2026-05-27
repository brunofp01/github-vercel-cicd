---
name: github-vercel
description: CI/CD com GitHub Actions + Vercel + Supabase. Ativar sempre que o usuário mencionar workflow, CI/CD, GitHub Actions, pull request, branch, pipeline, deploy, Vercel, migrations ou release.
license: MIT
---

# GitHub + Vercel + Supabase CI/CD

## Princípio Fundamental

**Não existe deploy manual.** O deploy é 100% automático via integração GitHub ↔ Vercel:

| Branch | Vercel | Supabase Migrations |
|--------|--------|---------------------|
| `main` | **Production** | ✅ Roda no merge |
| `feature/*` | **Preview** (URL única por branch) | ❌ Não roda |

O GitHub Actions roda **antes** do Vercel pegar o código.  
Se o CI falha → PR bloqueado → Vercel não recebe o push.

---

## Branching Strategy

```
feature/minha-feature
        │
        │  PR aberto → CI roda (lint + type-check)
        │  Vercel cria Preview URL automaticamente
        ▼
      main  →  Vercel Production + Supabase migrations
```

**Regras:**
- Nunca fazer push direto em `main`
- Sempre criar branch `feature/<descricao>` e abrir PR
- Nomear branches em kebab-case: `feature/auth-login`, `fix/botao-submit`

---

## GitHub Actions — Workflows

### 1. CI — roda em todo PR para main

`.github/workflows/ci.yml`

```yaml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  checks:
    name: Lint + Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm lint

      - run: pnpm type-check
```

> O nome do job (`checks`) é o que será adicionado ao Branch Protection como required status check.

### 2. Migrations — roda apenas no merge para main

`.github/workflows/migrate.yml`

```yaml
name: Supabase Migrations

on:
  push:
    branches: [main]

jobs:
  migrate:
    name: Run Migrations
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: supabase/setup-cli@v1
        with:
          version: latest

      - run: supabase db push --linked
        env:
          SUPABASE_ACCESS_TOKEN: ${{ secrets.SUPABASE_ACCESS_TOKEN }}
          SUPABASE_DB_PASSWORD: ${{ secrets.SUPABASE_DB_PASSWORD }}
```

> `environment: production` garante que só os secrets do ambiente `production` são acessíveis.

### 3. Release — changelog e tag automática (opcional)

`.github/workflows/release.yml`

```yaml
name: Release

on:
  push:
    branches: [main]

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: node
```

> Requer conventional commits. Cria PR de release automaticamente com changelog gerado.

---

## GitHub Environments e Secrets

**Configurar em:** Settings → Environments → New environment

| Environment | Branch restrita | Secrets necessários |
|-------------|----------------|---------------------|
| `production` | `main` | `SUPABASE_ACCESS_TOKEN`, `SUPABASE_DB_PASSWORD` |
| `preview` | (sem restrição) | Secrets do ambiente de preview se necessário |

**Importante:**
- O environment `production` deve ter **Deployment protection rules** ativado com a branch `main`
- Isso impede que qualquer workflow em branch de feature acesse secrets de produção
- Variáveis de ambiente da aplicação (NEXT_PUBLIC_*, API keys) ficam **no dashboard da Vercel**, não no GitHub

---

## Branch Protection Rules

**Configurar em:** Settings → Branches → Add protection rule → branch: `main`

```
✅ Require a pull request before merging
   ✅ Require approvals: 1 (ajustar conforme o time)

✅ Require status checks to pass before merging
   ✅ Require branches to be up to date
   → Status check: "checks" (nome do job no ci.yml)

✅ Do not allow bypassing the above settings
✅ Restrict who can push to matching branches
```

> Após criar o workflow e rodar o CI pela primeira vez, o status check "checks" aparece para ser selecionado.

---

## Pull Request Template

`.github/pull_request_template.md`

```markdown
## O que muda?

<!-- Descreva brevemente as mudanças -->

## Tipo de mudança

- [ ] `feat:` Nova feature
- [ ] `fix:` Correção de bug
- [ ] `chore:` Manutenção / dependências
- [ ] `refactor:` Refatoração sem mudança de comportamento
- [ ] Inclui migration de banco de dados

## Checklist

- [ ] `pnpm lint` passou localmente
- [ ] `pnpm type-check` passou localmente
- [ ] Migration testada localmente com `supabase db reset` (se aplicável)
- [ ] Variáveis de ambiente novas documentadas
```

---

## Automações de PR (opcional)

`.github/workflows/pr-automation.yml`

```yaml
name: PR Automation

on:
  pull_request:
    types: [opened, ready_for_review]

jobs:
  auto-assign:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.addAssignees({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              assignees: [context.actor]
            })
```

---

## Supabase no Pipeline — Fluxo Completo

```
Desenvolvimento local
      │
      │  supabase db diff -f nome_migration
      │  → gera arquivo em supabase/migrations/
      │
      ▼
  Commit + Push feature branch
      │
      │  CI roda lint + type-check
      │  (migrations NÃO rodam no PR)
      │
      ▼
  Merge em main
      │
      │  workflow migrate.yml dispara
      │  supabase db push --linked
      │
      ▼
  Banco de produção atualizado
  Vercel deploy começa em paralelo
```

**Variáveis necessárias no GitHub (Environment: production):**
- `SUPABASE_ACCESS_TOKEN` — Settings → Access Tokens no dashboard Supabase
- `SUPABASE_DB_PASSWORD` — senha do banco de produção

**Para linkar o projeto localmente:**
```bash
supabase link --project-ref <project-ref>
```

---

## Actions — Referência Rápida

| Action | Versão | Quando usar |
|--------|--------|-------------|
| `actions/checkout` | v4 | Primeiro passo em todo job |
| `pnpm/action-setup` | v4 | Antes do setup-node quando usa pnpm |
| `actions/setup-node` | v4 | Instalar Node + cache pnpm |
| `supabase/setup-cli` | v1 | Jobs que rodam migrations |
| `googleapis/release-please-action` | v4 | Releases e changelog automático |
| `actions/github-script` | v7 | Automações via API do GitHub |

**Padrão pnpm obrigatório** — sempre nessa ordem:

```yaml
- uses: actions/checkout@v4
- uses: pnpm/action-setup@v4
  with:
    version: 9
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'pnpm'
- run: pnpm install --frozen-lockfile
```

> `--frozen-lockfile` garante instalação determinística — falha se o lockfile estiver desatualizado.

---

## Semantic Versioning e Conventional Commits

**Formato de commit:**

```
<tipo>(<escopo opcional>): <descrição>

feat(auth): adicionar login com Google
fix(api): corrigir timeout na rota de pagamentos
feat!: remover suporte a IE11
chore: atualizar dependências
```

| Tipo | Versão | Quando usar |
|------|--------|-------------|
| `feat` | minor (1.x.0) | Nova funcionalidade |
| `fix` | patch (1.0.x) | Correção de bug |
| `feat!` / `BREAKING CHANGE` | major (x.0.0) | Breaking change |
| `chore`, `docs`, `refactor` | nenhuma | Sem impacto de versão |

> Com `release-please` ativo, um PR de release é criado automaticamente a cada push em `main` com commits relevantes. O merge desse PR cria a tag e o GitHub Release com changelog.

---

## Diagnóstico Rápido

| Sintoma | Causa provável | Solução |
|---------|---------------|---------|
| CI passa mas Vercel não deploya | Vercel não conectado ao repo | Verificar integração no dashboard Vercel |
| Migrations não rodam | workflow só dispara em push para `main` | Confirmar que o merge foi feito |
| Secret não encontrado no CI | Environment errado no workflow | Verificar `environment:` no step |
| Status check não aparece no Branch Protection | Job nunca rodou ainda | Abrir um PR de teste para disparar o CI |
| `pnpm install` falha no CI | lockfile desatualizado | Rodar `pnpm install` localmente e commitar o lockfile |
