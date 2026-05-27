# github-vercel-cicd

Claude Code skill para CI/CD com GitHub Actions + Vercel + Supabase.

## O que esta skill cobre

- **Branching strategy** — `main` → Vercel Production, `feature/*` → Vercel Preview
- **GitHub Actions** — workflows de lint, type-check e Supabase migrations
- **GitHub Environments** — secrets separados por ambiente (production / preview)
- **Branch protection rules** — required checks antes do merge
- **PR templates** — checklist e automações
- **Supabase CLI no pipeline** — migrations automáticas no merge para main
- **Actions úteis** — checkout, pnpm, setup-node, supabase-cli
- **Semantic versioning** — conventional commits + release-please

## Stack

- Package manager: **pnpm**
- Deploy: **Vercel** (automático via push, sem comandos manuais)
- Banco: **Supabase**
- CI: **GitHub Actions**

## Instalação

```bash
# No Claude Code
/plugin marketplace add brunopereira/github-vercel-cicd
/plugin install github-vercel-cicd@github-vercel-cicd
```

## Triggers

A skill é ativada automaticamente quando você mencionar:
`workflow`, `CI/CD`, `GitHub Actions`, `pull request`, `branch`, `pipeline`, `deploy`, `Vercel`, `migrations`, `release`

## Licença

MIT
