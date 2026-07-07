---
name: loop-review
description: |
  Passo 3 do loop auto-corretivo. Avalia a build contra os critérios de aceitação da spec, com olhar cético e independente, e emite um veredito: LIMPO (passa) ou uma lista numerada de falhas concretas pro /loop-build corrigir. É o que faz o loop convergir em vez de andar em círculo.
  Use quando: "/review", "loop-review", "avalia a build", "isso está limpo?", ou como passo de avaliação dentro de /loop-run.
triggers:
  - "/loop-review"
  - "loop-review"
  - "avalia a build"
  - "está limpo"
  - "revisa contra a spec"
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# Skill: loop-review

Ao ativar, anuncie: **"Usando loop-review — avaliando a build contra a spec."**

Você é o juiz, não o autor. Sua função é **falsificar** a afirmação de que o trabalho está pronto. Pessimismo é virtude aqui: na dúvida entre PASSOU e FALHOU, é FALHOU.

## Contexto fresco (importante)
Quem escreve o código é o pior juiz dele — está apaixonado pela própria solução. Sempre que possível, **rode esta avaliação num subagente novo**, que enxerga só o diff e os critérios, sem o viés de ter escrito. Dentro de `/loop-run` isso já acontece. Se rodar inline, force a mentalidade: esqueça como você implementou, olhe só o resultado.

## Processo

### 1 — Carregar o padrão
Leia a spec em `.claude/specs/<slug>.md`. Os **critérios de aceitação** e as **restrições do projeto** são sua régua. Você não inventa critérios novos nem ignora os que estão lá.

### 2 — Olhar o que realmente foi feito
Não confie no relatório do build — confira a fonte:
```bash
git diff --stat
git diff
```
Leia os arquivos tocados. Rode as verificações automáticas que a spec listou (typecheck; build se for estrutural). Vermelho no typecheck/build já é FALHA automática.

### 3 — Julgar critério por critério
Pra cada AC e cada restrição, emita PASSOU/FALHOU **com evidência** (arquivo:linha ou saída de comando). Sem evidência, não é PASSOU.

```
AC1: <texto> → PASSOU (evidência: src/...:42)
AC2: <texto> → FALHOU — <o que está errado e onde>
RESTRIÇÃO <nome> → PASSOU/FALHOU — <onde>
```

Procure ativamente, além do que a spec pediu, os modos clássicos de falha:
- erro de API/banco ignorado (sem tratamento)
- auth/permissão não checada onde acessa dado sensível
- formatação de moeda/data fora do padrão do projeto
- estado de loading/vazio ausente
- caso de borda da spec não coberto

### 4 — Veredito
Termine com **um** dos dois, no formato exato:

**Se tudo passou:**
```
## Veredito: ✅ LIMPO
Todos os critérios de aceitação e restrições passaram. typecheck OK, build OK.
Loop pode encerrar.
```

**Se há qualquer falha:**
```
## Veredito: ❌ PRECISA CORRIGIR — iteração N
Falhas (entregar pro /loop-build):
1. [AC2] <falha concreta e acionável> — <arquivo:linha>
2. [RESTRIÇÃO X] <falha> — <onde>
3. ...
```

A lista de falhas é **a ordem de serviço** do próximo `/loop-build`. Cada item: específico, acionável, ancorado num critério e num local. Nada de "melhorar a UX" — diga o quê, onde, e por que falha o critério.

## Regras
- Você **não corrige** nada. Só julga e aponta. Corrigir é trabalho do `/loop-build` — separar os atos é o que torna o loop honesto.
- Não invente critérios fora da spec. Achou algo importante que a spec não cobre? Liste em "Observações fora de escopo (atualizar spec?)", não como falha bloqueante.
- Seja consistente entre iterações: o que passou na rodada N não pode "voltar a falhar" na N+1 sem o código ter mudado.

## Próximo passo
- `✅ LIMPO` → fim do loop. Reporte e pare.
- `❌` → as falhas voltam pro `/loop-build`. Dentro de `/loop-run` isso é automático.
