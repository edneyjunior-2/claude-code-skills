---
name: orquestrar
description: >
  Protocolo de orquestração de tarefas de construção. O modelo TOP (Opus) mapeia o plano, escreve as
  specs e revisa; subagentes em modelos mais baratos/rápidos e capazes (Sonnet) constroem;
  SEMPRE pelo loop (spec → build ⇄ review). Use para qualquer feature/tarefa de construção
  não-trivial, ou quando o usuário pedir "orquestrar", "fan-out", "construir em paralelo",
  "dividir em agentes", "faz o fluxo com Opus e dispara Sonnet".
user-invocable: true
---

Ao ativar, anuncie: **"Usando orquestrar — Opus planeja, Sonnet constrói enxuto (ponytail), tudo pelo loop."**

## Princípio
Cérebro caro pensa, mão barata constrói enxuto, e nada vai pro código sem alvo escrito e revisão independente.
1. **Planejar/mapear/revisar = modelo TOP (Opus).** Decompor o trabalho, escrever a spec, aplicar operações privilegiadas e fazer a revisão final é sempre no Opus.
2. **Construir = modelo mais barato, rápido e capaz (Sonnet).** A implementação vai para subagentes Sonnet (`Agent` com `model: 'sonnet'`).
3. **Sempre o loop.** Toda construção passa por `spec → build ⇄ review` (ver skills `loop-spec`, `loop-build`, `loop-review`). Nunca pular para o código sem spec.
4. **Construir preguiçoso (ponytail embutido).** A solução mais simples que funciona, sempre. A escada (pare no 1º degrau que segura): (1) precisa existir? senão pula e diz numa linha — YAGNI; (2) stdlib resolve?; (3) recurso nativo da plataforma (constraint no banco, `<input type=...>`, CSS) antes de código?; (4) dependência JÁ instalada?; (5) dá em uma linha?; (6) só então o mínimo de código. Sem abstração de uso único, sem boilerplate "pra depois", menos arquivos, diff mais curto, deleção antes de adição. **NUNCA corta:** segurança, validação em fronteira de confiança, tratamento de erro que evita perda de dado, acessibilidade básica, nem o que o usuário pediu explicitamente. Lógica não-trivial deixa UM check rodável (assert/`demo()`). O Opus escreve a spec já cortando o excesso; o build cumpre a escada; o review cobra.

## Passos

### 0 — Mapear (Opus)
Entenda o pedido e **decomponha em frentes (streams) com lanes de arquivos DISJUNTAS** (dois streams nunca editam o mesmo arquivo). Identifique operações privilegiadas (aplicar migration no banco, deploy, push, criar bucket) — essas ficam com o Opus, NUNCA com os subagentes.

### 1 — Spec por stream (Opus, via loop-spec)
Para cada stream, escreva `.claude/specs/<slug>.md` com **critérios de aceitação verificáveis**. A spec já fixa a lane de arquivos e diz "não aplicar migrations / não tocar fora da lane".

### 2 — Build em paralelo (subagentes Sonnet)
Dispare um subagente por stream com `Agent`, `model: 'sonnet'`, `run_in_background: true`. Cada prompt deve conter:
- o caminho da spec + contexto e os arquivos-exemplo a ler para pegar as convenções;
- a **lane de arquivos** permitida e a proibição de tocar fora dela / em arquivos compartilhados de outro stream;
- "**self-verify** com o typecheck/lint/teste do projeto (ex.: `npx tsc --noEmit`); ignore erros em arquivos fora da sua lane (outro agente trabalha em paralelo); deixe os SEUS arquivos limpos";
- "**não aplique migrations** nem operações no banco/deploy — só escreva os arquivos; o Opus aplica depois";
- "**ponytail**: entregue a solução mais simples que funciona — sem abstração de uso único, sem dependência nova pro que cabe em poucas linhas, menos arquivos, diff mais curto; reuse o que já existe no projeto. Mas NÃO corte segurança/validação/erro/o que a spec pede. Marque simplificações deliberadas com `// ponytail: ...`";
- o que devolver no relatório (arquivos criados + confirmação do typecheck + snippets de wiring se houver).

### 3 — Review independente (Opus, via loop-review)
Para cada stream, rode `/loop-review` num **subagente fresco** contra a spec. Se vier `❌`, devolva a lista de falhas ao build (loop-build, modo correção) e repita até `✅ LIMPO` (teto ~5 iterações). Para UI, inclua **revisão visual** (screenshot headless + leitura do PNG). O review reprova não só bugs, mas **over-engineering** (abstração desnecessária, dependência nova evitável, arquivos/camadas a mais, config pra valor fixo) — e também o oposto: simplificação que cortou segurança/validação/erro.

### 4 — Integração e operações privilegiadas (Opus)
Depois que os streams estão LIMPOS: rode um typecheck **integrado** do projeto inteiro, resolva qualquer conflito de fronteira, **aplique as migrations** no banco (com autorização do usuário para ações irreversíveis), faça o wiring compartilhado (menu/navegação/gating) que os agentes deixaram como snippet, e **commite** (com o rodapé Co-Authored-By).

## Regras
- **Lanes disjuntas** evitam conflito; se dois streams precisam do mesmo arquivo, serialize-os ou faça o Opus costurar depois.
- **Operação privilegiada (DB/deploy/push/secret) = só Opus**, e ações irreversíveis pedem OK do usuário.
- **Honestidade do loop:** o review é independente do build; nunca o mesmo contexto se autoaprova. Se não converge, escale ao usuário.
- **Use o agente certo:** encaminhe cada tarefa a um agente especializado adequado (ex.: um agente de domínio jurídico para tarefas jurídicas; um agente de pesquisa para pesquisa; etc.).
- Escale o paralelismo ao tamanho do pedido — 1 stream para algo pequeno, vários para um épico.

## Próximo passo
Mapeie, escreva as specs, dispare os Sonnet, revise, integre. O Opus nunca "vira a mão de obra" do que um Sonnet constrói igual de bem — ele projeta e garante a qualidade.
