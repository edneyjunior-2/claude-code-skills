# claude-code-skills

Conjunto curado de **skills de fluxo de desenvolvimento com IA** para o [Claude Code](https://claude.com/claude-code). É a minha metodologia de trabalho, empacotada em skills genéricas — funcionam em **qualquer projeto ou stack**.

A ideia central: nada vai pro código sem **alvo escrito** e **revisão independente**, construindo sempre o **mínimo que funciona** e **auditando antes de subir**.

- 🔁 **Loop auto-corretivo** — `spec → build ⇄ review`, repete até o review dar LIMPO.
- 🧠 **Orquestração** — modelo forte planeja e revisa; modelo barato constrói.
- ✂️ **Disciplina** — fazer o mínimo (YAGNI) e caçar bug antes da produção.

## Como usar

Cada pasta `<categoria>/<skill>/SKILL.md` é uma skill do Claude Code.

**Global (vale em todo projeto)** — symlink de cada skill em `~/.claude/skills/`:
```bash
git clone https://github.com/edneyjunior-2/claude-code-skills.git
for d in claude-code-skills/*/*/; do
  ln -sfn "$PWD/$d" "$HOME/.claude/skills/$(basename "$d")"
done
```

**Por projeto** — copie a pasta da skill para `.claude/skills/` do projeto (a versão local ganha da global).

Depois é só invocar (ex.: `/loop-run`, `/orquestrar`, `/ponytail`, `/codebase-guardian`) ou deixar o Claude acionar pelo gatilho descrito em cada skill.

## Skills

### 🔁 loop/ — loop auto-corretivo + orquestração
| Skill | O que é / quando usar |
|---|---|
| **loop-spec** | Passo 1: transforma uma ideia solta numa spec escrita com **critérios de aceitação verificáveis**. Use antes de codar — é o alvo do build e do review. |
| **loop-build** | Passo 2: implementa a spec seguindo as convenções do projeto e roda as verificações. Use ao construir uma spec ou como passo do `loop-run`. |
| **loop-review** | Passo 3: um juiz cético avalia a build contra a spec e emite **LIMPO** ou uma lista numerada de falhas acionáveis. É o que faz o loop convergir. |
| **loop-run** | Pipeline ponta a ponta (`spec → build ⇄ review → gate de CI → commit → deploy gated`) que roda o ciclo sozinho até dar LIMPO. O "deixa rodando até ficar certo". |
| **orquestrar** | Modelo TOP planeja/escreve specs/revisa; subagentes baratos constroem enxuto, sempre pelo loop. Para features não-triviais ou fan-out em paralelo (lanes disjuntas + review adversarial). |

### 🧰 geral/ — disciplina & utilidades
| Skill | O que é / quando usar |
|---|---|
| **ponytail** | Força a solução mais **preguiçosa que funciona** — YAGNI, stdlib/recursos nativos antes de código custom ou dependências. Contra over-engineering, boilerplate e bloat. Níveis lite/full/ultra. |
| **codebase-guardian** | **Audit swarm**: varre o projeto por classes de bug recorrentes (config/secrets, auth/RLS/privesc, corridas de dinheiro, gotchas de banco, open-redirect, PDF, hooks) com causa-raiz rigorosa e verificação adversarial. Revisão de segurança/qualidade antes da prod. |
| **finish-branch** | Finaliza uma branch com segurança: typecheck + testes, detecta worktree, e oferece 4 opções (merge local, PR, manter, descartar). Ao encerrar o trabalho de uma branch. |
| **pt-br-grammar-review** | Revisor de gramática, ortografia e estilo em **português brasileiro** (Acordo de 1990 + voz de marca configurável). Ao escrever/revisar/polir qualquer texto público em pt-BR. |
| **awesome-design** | Índice de **fontes curadas de design** (design systems, inspiração, paletas, fontes, ícones) pra consultar antes de projetar ou redesenhar uma tela/landing/componente. |
| **ouvir-audio** | Transcreve **localmente** (whisper.cpp) áudios e vídeos baixados, geralmente do WhatsApp, e apaga o áudio depois. Gravação de tela vira quadros para o Claude olhar. Nada sai da máquina. |

## Filosofia (em 3 frases)

1. **Alvo escrito primeiro.** Sem spec com critérios verificáveis, o "pronto" é chute.
2. **Quem constrói não se aprova.** O review roda em contexto fresco e independente.
3. **O mínimo que funciona.** Complexidade só quando o critério exige — nunca por hábito.

## Licença

[MIT](./LICENSE) — use, adapte e compartilhe à vontade.
