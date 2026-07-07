---
name: loop-run
description: |
  Pipeline auto-corretivo ponta a ponta: roda o ciclo inteiro sozinho — spec → (build ⇄ review)* → gate de CI local (lint/typecheck/build) → commit → deploy (gated). Constrói, avalia contra a spec em contexto fresco, corrige o que falhou, repete até o review dar LIMPO, roda o gate do CI, commita e para pro OK de deploy (ou deploya sozinho se o usuário pedir "autônomo"). É o "deixa rodar" que drena o backlog.
  Use quando: "/loop-run", "roda o loop", "loop até limpar", "faz isso até passar", "deixa rodando até ficar certo", "pipeline autônomo", "faz e deploya".
triggers:
  - "/loop-run"
  - "loop-run"
  - "roda o loop"
  - "loop até limpar"
  - "até passar"
  - "deixa rodando até ficar certo"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Agent
---

# Skill: loop-run

Ao ativar, anuncie: **"Usando loop-run — rodando o ciclo spec → build ⇄ review até limpar."**

Orquestra os três passos num sistema fechado. Você não decide "tá bom o suficiente" no olho — quem decide é o `/loop-review` contra a spec. Você só roda o ciclo até ele dizer LIMPO.

## O ciclo (híbrido Ponytail + loop)

```
Ponytail Check → /loop-spec → [ /loop-build ⇄ /loop-review ] → gate CI + commit → (deploy*)
   (escada)       (mínimo real)      repete até LIMPO           (Passo 5)      (*só com OK)
```

O **Ponytail Check** já está embutido no `/loop-spec` (Passo 0). Não pule. Ele define o piso de complexidade — a spec e o build nunca devem superar o mínimo necessário.

## Parâmetros
- **MAX_ITER = 5** (teto de rodadas build⇄review). Evita loop infinito.
- Pode ser sobrescrito pelo usuário ("roda o loop com até 8 iterações").
- **DEPLOY = gated** (padrão). O loop vai sozinho até o commit local; push/deploy em prod só depois do **OK explícito** do usuário. O usuário destrava o modo ponta-a-ponta dizendo "autônomo" / "loop e deploya" / "vai até o deploy" no início — aí o Passo 5 empurra e deploya sem parar (mas ainda para em qualquer ação IRREVERSÍVEL fora push/deploy: migration destrutiva, delete de dado, troca de secret).

## Processo

### Passo 0 — Spec (com Ponytail embutido)
Existe `.claude/specs/<slug>.md` pra esta tarefa?
- **Não** → rode `/loop-spec` primeiro (inclui o Ponytail Check obrigatório) e **pare pra confirmação do usuário** antes de seguir. Spec errada estraga todo o loop; vale a pausa.
- **Sim** → verifique se a seção "Ativos existentes" foi preenchida. Se não foi, rode o Ponytail Check agora antes de buildar.

### Passo 1 — Build (iteração N)
Rode `/loop-build`.
- Iteração 1: implementa todos os critérios **respeitando o escopo mínimo definido pelo Ponytail Check na spec**.
- Iterações seguintes: corrige **só** a lista de falhas que o review devolveu.
- Regra Ponytail no build: se durante a implementação você encontrar algo já existente que resolve parte do critério, use — não crie duplicata. Anote com `// ponytail: reutilizando <X>`.

### Passo 2 — Review em contexto fresco
Rode a avaliação **num subagente novo** (ferramenta Agent), de preferência com o modelo mais forte disponível — o gatekeeper crítico deve rodar sem o viés de quem escreveu o código. Passe pro subagente: o caminho da spec, o `git diff`, e a instrução do `/loop-review`. Ex.:

> Agent({ prompt: "Use o protocolo da skill loop-review. Spec em `.claude/specs/<slug>.md`. Avalie o diff atual contra os critérios de aceitação e restrições. Rode o typecheck e, se estrutural, o build do projeto. Devolva o veredito no formato exato: `✅ LIMPO` ou `❌ PRECISA CORRIGIR` com a lista numerada de falhas ancoradas em AC e arquivo:linha. Não corrija nada." })

### Passo 3 — Decidir
- Veredito **✅ LIMPO** → **encerra**. Vá pro Passo 4.
- Veredito **❌** → pegue a lista de falhas, volte ao **Passo 1** com ela, incremente N.
- **N atingiu MAX_ITER sem limpar** → **pare** e reporte honestamente: quais critérios ainda falham, o que foi tentado em cada rodada, e por que não convergiu. Não declare vitória no estouro.

### Passo 4 — Done
Reporte:
```
## Loop concluído — ✅ LIMPO em N iteração(ões)
Spec: .claude/specs/<slug>.md
Critérios: todos passaram
Arquivos finais tocados: <lista>
typecheck OK · build OK
```
Atualize o status no topo da spec pra `concluída`. Depois siga pro **Passo 5** (fechamento).

### Passo 5 — Fechamento: gate de CI local → commit → deploy (gated)
Só depois de **✅ LIMPO**. Automatize até o commit; o deploy respeita o parâmetro DEPLOY.

1. **Gate de CI local** (o mesmo que o CI roda — nunca commite com ele vermelho). Rode os checks que o seu projeto usa; exemplos ilustrativos:
   - se há migration nova: confira o **prefixo/versão único** pra não colidir com outra migration;
   - lint → **0 errors** (warnings ok);
   - typecheck → limpo;
   - build → compila.
   - **Falhou?** volte ao **Passo 1** com os erros como lista de falhas. Não avance com gate vermelho.
2. **Verificação adversarial final** (para mudança sensível — dinheiro, auth, controle de acesso, migração): rode um subagente fresco pra caçar defeito no diff integrado. Achou defeito real → Passo 1. Limpo → segue.
3. **Commit local**. Se o seu fluxo usa um rodapé de coautoria, aplique-o. Se estiver na branch default, crie branch antes (a menos que o projeto deploye direto da branch principal — respeite a convenção do projeto).
4. **Push / deploy:**
   - **DEPLOY = gated (padrão):** PARE aqui e peça o **OK do usuário** pra push/deploy. Mostre o `git diff --stat` e a mensagem de commit. Push/deploy em prod é a ação sensível que sempre precisa de autorização.
   - **DEPLOY = autônomo** (usuário destravou no início): `git push` → aguarde o deploy → confirme que subiu com sucesso → reporte a URL/status. Ainda assim, pare pra pedir OK em ação IRREVERSÍVEL não-deploy (migration destrutiva, delete de dado, rotação de secret).
5. **Reporte** o resultado final conciso: commit hash, gate (lint/typecheck/build), e status do deploy (ou "aguardando seu OK pra deployar").

## Telemetria a cada rodada
Mostre uma linha de progresso pro usuário acompanhar:
```
🔁 Iteração 2/5 — review apontou 3 falhas → corrigindo...
🔁 Iteração 3/5 — review: ✅ LIMPO
```

## Regras
- **Honestidade acima de fechar o loop.** Se não converge, diga. Loop que "passa" mentindo é pior que loop que admite que travou.
- O review é **independente** do build — sempre subagente fresco, nunca o mesmo contexto se autoaprovando.
- Convergência: se a mesma falha aparece 2 rodadas seguidas sem mudar, pare e escale pro usuário — provavelmente a spec está ambígua ou falta uma decisão humana.
- **Ponytail é o piso, não o teto.** Se o critério exige complexidade real, build com complexidade real. Ponytail evita complexidade desnecessária — não corta o que é necessário.
- Respeite o `CLAUDE.md`/convenções do projeto atual em tudo.

## Os três passos avulsos
Quem quiser controle manual roda separado: `/loop-spec`, `/loop-build`, `/loop-review`. O `/loop-run` é só o automático por cima deles.
