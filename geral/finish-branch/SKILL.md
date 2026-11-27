---
name: finish-branch
description: Finaliza uma branch com segurança quando a implementação terminou e os testes passam — verifica tipos e testes, detecta worktree e oferece 4 caminhos (merge local, PR, manter, descartar). Use ao encerrar o trabalho de uma branch, ou quando o usuário disser "finaliza a branch", "terminei", "pode integrar".
---

# Skill: finish-branch

Finaliza uma branch de desenvolvimento com segurança.

Ao ativar esta skill, anuncie: "Usando a skill finish-branch para finalizar o trabalho."

## Processo (6 passos obrigatórios)

### Passo 1 — Verificar TypeScript

Rode a verificação de tipos. Em monorepos com mais de um projeto, rode uma vez por projeto (em paralelo):

```bash
npx tsc --noEmit 2>&1 | head -30
```

```bash
# exemplo para um subprojeto do monorepo
cd <subprojeto> && npx tsc --noEmit 2>&1 | head -30
```

Se qualquer um retornar erros: **pare aqui**, mostre os erros e não prossiga. Não ofereça opções de merge com tipos quebrados.

> Adapte o comando à stack do projeto (ex.: `tsc`, `mypy`, `go vet`, o linter/typechecker que o projeto usar). Os exemplos aqui são ilustrativos.

### Passo 2 — Rodar testes

```bash
npm test -- --passWithNoTests 2>&1 | tail -20
```

Se testes falharem: **pare aqui**, mostre as falhas. Não prossiga.

### Passo 3 — Verificar estado do git

```bash
git status --short
git log --oneline -5
```

Informe quantos arquivos estão modificados/não-commitados e mostre os últimos commits.

### Passo 4 — Detectar ambiente

```bash
git rev-parse --git-dir
git rev-parse --git-common-dir
```

- Se `git-dir == git-common-dir`: repositório normal (branch local)
- Se diferentes: worktree isolada

Identifique também a branch base (normalmente `main`):

```bash
git merge-base HEAD main
git log --oneline main..HEAD
```

Mostre quantos commits estão à frente da main.

### Passo 5 — Apresentar opções

Mostre exatamente **4 opções** (sem explicações longas):

```
O que fazer com esta branch?

1. Merge em main (localmente)
2. Push e criar Pull Request
3. Manter como está
4. Descartar este trabalho
```

Para worktree em HEAD detached, mostre apenas 3 opções (sem opção 1).

Aguarde a escolha do usuário.

### Passo 6 — Executar escolha

**Opção 1 — Merge local:**
- `git checkout main && git pull origin main`
- `git merge <branch-atual>`
- Re-rodar a verificação de tipos (em todos os projetos do monorepo) para confirmar merge limpo
- Deletar branch: `git branch -d <branch>`
- Se era worktree: `git worktree remove <path> && git worktree prune`

**Opção 2 — Pull Request:**
- `git push -u origin <branch>`
- `gh pr create` com título e corpo no idioma do projeto
- NÃO remover worktree (iteração de review pode continuar)

**Opção 3 — Manter:**
- Reportar o path atual da branch/worktree
- Não fazer nada

**Opção 4 — Descartar:**
- Exigir confirmação digitada: o usuário deve digitar `descartar`
- Mostrar exatamente o que será deletado permanentemente
- Só então: `git checkout main && git branch -D <branch>`
- Se era worktree: `git worktree remove --force <path> && git worktree prune`

## Regras invioláveis

- **NUNCA** force-push em `main`
- **NUNCA** oferecer merge com verificação de tipos com erros
- **Commits e PR no idioma padrão do projeto** (siga a convenção do repositório)
- **NUNCA** remover worktrees que não foram criadas por esta skill
- `git worktree remove` SEMPRE rodar a partir da raiz do repo, nunca de dentro da worktree

## Tabela de referência rápida

| Opção | Merge | Push | Remove worktree | Deleta branch |
|-------|-------|------|-----------------|---------------|
| 1. Merge local | sim | não | sim | sim (soft) |
| 2. Pull Request | não | sim | não | não |
| 3. Manter | não | não | não | não |
| 4. Descartar | não | não | sim | sim (force) |

## Red flags — nunca fazer

- Prosseguir com verificação de tipos com erros ou testes falhando
- Oferecer opções antes de rodar verificações
- Fazer merge sem re-verificar os tipos após o merge
- Deletar trabalho sem confirmação digitada
- Rodar `worktree remove` de dentro da worktree sendo removida
- Criar PR num idioma diferente da convenção do projeto
