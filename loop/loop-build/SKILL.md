---
name: loop-build
description: |
  Passo 2 do loop auto-corretivo. Implementa a spec atual (.claude/specs/<slug>.md) seguindo as convenções do projeto, depois roda as verificações automáticas. Quando chamado dentro do loop, recebe a lista de falhas do /loop-review e corrige SÓ o que falhou.
  Use quando: "/build", "loop-build", "implementa a spec", "constrói isso", ou como passo de implementação dentro de /loop-run.
triggers:
  - "/build"
  - "loop-build"
  - "implementa a spec"
  - "constrói"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
---

# Skill: loop-build

Ao ativar, anuncie: **"Usando loop-build — implementando contra a spec."**

Você implementa contra um alvo escrito. Não improvise além da spec; não deixe critério de fora.

## Processo

### 1 — Carregar a spec
Leia `.claude/specs/<slug>.md`. Se houver mais de uma spec, use a mais recente ou pergunte qual. Se não existir spec, **pare** e recomende rodar `/loop-spec` primeiro — build sem alvo é palpite.

### 2 — Modo: primeira build vs. correção
- **Primeira passada:** implemente todos os critérios de aceitação.
- **Dentro do loop (correção):** o `/loop-review` te entrega uma lista numerada de falhas. Corrija **exatamente essas falhas** — não refatore o que já passou, não introduza escopo novo. Cada falha resolvida deve mapear pra um critério (AC) que estava falhando.

### 3 — Seguir as convenções do projeto
Antes de codar, **leia o `CLAUDE.md`/convenções do repositório atual** e siga à risca: stack, padrões de código, idioma das mensagens, formatação, controle de acesso, biblioteca de UI, tratamento de erro. Se o projeto define agentes/subagentes especializados, recrute-os em vez de resolver tudo na mão, e rode os independentes em paralelo.

Regras universais que valem em qualquer projeto:
- Nunca ignore erro retornado por API/banco — trate e dê feedback ao usuário.
- Toda operação assíncrona tem estado de loading; toda lista tem estado vazio.
- Cheque auth/permissão onde houver acesso a dados sensíveis.
- Não reinvente componente base que a UI lib do projeto já oferece.

### 4 — Verificação própria (antes de entregar)
Rode o que a spec listou em "Verificações automáticas" (typecheck no mínimo; build se a mudança for estrutural). **Não entregue com o typecheck ou o build quebrado** — corrija antes de passar a vez pro review.

### 5 — Relatório de build
Termine com um relatório curto que o `/loop-review` vai usar:
```
## Build — iteração N
Spec: .claude/specs/<slug>.md
Arquivos tocados:
- <caminho> — <o que mudou>
Critérios endereçados nesta passada: AC1, AC2, ...
Falhas corrigidas (se correção): <as que vieram do review>
typecheck: OK | build: OK
```

## Regras
- A spec manda. Surgiu algo fora dela durante o build? Anote no relatório como "fora de escopo — atualizar spec?" em vez de implementar por conta.
- Não marque critério como feito sem ter realmente feito. O review vai conferir e o loop não fecha com mentira.

## Próximo passo
`/loop-review` avalia esta build contra a spec. Dentro de `/loop-run` isso é automático.
