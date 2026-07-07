---
name: loop-spec
description: |
  Passo 1 do loop auto-corretivo. Transforma uma ideia solta numa especificação escrita com CRITÉRIOS DE ACEITAÇÃO verificáveis — o padrão que o /loop-review vai usar pra medir se o trabalho está "limpo". Sem spec, o loop não tem alvo.
  Use quando: "cria a spec", "especifica isso", "/spec", "escreve a spec de X", ou como primeiro passo antes de /loop-build.
triggers:
  - "/spec"
  - "loop-spec"
  - "cria a spec"
  - "especifica"
  - "escreve a spec"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
---

# Skill: loop-spec

Ao ativar, anuncie: **"Usando loop-spec — escrevendo a especificação com critérios de aceitação."**

Esta é a **fundação do loop**. O loop só funciona porque existe um padrão objetivo contra o qual o build é medido. Spec ruim = review inútil = loop infinito. Invista aqui.

## Princípio

> Um critério de aceitação só presta se um revisor cético, lendo só o diff, conseguir marcar PASSOU ou FALHOU sem te perguntar nada.

Nada de "deve funcionar bem" ou "boa UX". Cada critério é uma afirmação **falsificável**.

## Processo

### 0 — Ponytail Check (obrigatório, antes de tudo — idealmente com o modelo mais capaz disponível)

Antes de escrever qualquer critério, percorra a escada:

1. **Isso precisa existir?** Se não, diga em uma linha e pare. (YAGNI)
2. **O stdlib ou a plataforma já resolve?** Use.
3. **Uma dependência já instalada cobre?** Use. Nunca adicione pacote novo para o que poucas linhas fazem.
4. **Existe componente / função / rota no projeto que já faz isso?** Grep/Glob antes de inventar. Reutilize.
5. **A mudança necessária é uma linha?** Uma linha.
6. **Só então:** define o mínimo que funciona.

Documente o que encontrou na seção **"Ativos existentes"** da spec (veja template abaixo).  
Os critérios de aceitação devem refletir o **mínimo real** — não o máximo imaginado.  
Se a escada parar no rung 1–4, a spec é menor (ou não existe). Registre isso como premissa.

> **Nunca simplifique:** validação de input, tratamento de erros que evitam perda de dados, segurança, acessibilidade, ou algo que o usuário pediu explicitamente.

### 1 — Entender a ideia (mínimo de perguntas)
Leia o pedido. Só pergunte se houver ambiguidade que mude o que será construído — no máximo 1 a 3 perguntas. Se der pra assumir um default sensato, assuma e registre como premissa.

### 2 — Mapear o contexto do projeto
Antes de escrever, varra o que já existe pra a spec ser realista. Use Glob/Grep pra achar arquivos, componentes e convenções. **Leia o `CLAUDE.md` (ou equivalente) do projeto atual** e respeite o stack, os padrões de código e as regras dele — a spec tem que caber na realidade deste repositório, não num genérico.

### 3 — Escrever a spec
Salve em `.claude/specs/<slug>.md` (slug curto em kebab-case derivado da ideia). Crie a pasta se não existir. Estrutura **obrigatória**:

```markdown
# Spec: <título>

> Status: rascunho · Criada por loop-spec · Iteração do loop: 0

## Objetivo
<1-2 frases: o problema do usuário que isso resolve, não a solução técnica>

## Ativos existentes (Ponytail check)
<o que já existe no projeto que pode ser reutilizado — componentes, funções, rotas, tabelas>
- `<caminho>` — <o que já faz e como será reutilizado>
- Mudança necessária: <descrição mínima do delta real>

## Escopo
**Dentro:** <o que será feito — calibrado pelo Ponytail check acima>
**Fora:** <o que explicitamente NÃO será feito nesta iteração>

## Comportamento esperado
<narrativa curta do fluxo: o que o usuário faz e o que acontece>

## Critérios de aceitação
<checklist verificável — cada item PASSA ou FALHA objetivamente>
- [ ] AC1: <afirmação falsificável>
- [ ] AC2: ...
- [ ] AC3: ...

## Restrições do projeto
<extraídas do CLAUDE.md/convenções do repo atual — marque as que se aplicam>
- [ ] <idioma das mensagens, formatação de moeda/data, etc.>
- [ ] <controle de acesso / auth / permissões, se houver>
- [ ] <biblioteca de UI / padrão de componentes a usar>
- [ ] <estados de loading e vazio, tratamento de erro>
- [ ] <outras regras específicas deste projeto>

## Arquivos / áreas prováveis
- <caminho> — <o que muda>

## Casos de borda
- <entrada inválida, vazio, erro de rede, permissão negada, duplicação...>

## Verificações automáticas que o review deve rodar
- <comando de typecheck do projeto, ex.: npx tsc --noEmit>
- <comando de build, se a mudança for estrutural>
- <teste/lint específico, se houver>
```

### 4 — Confirmar
Mostre ao usuário o caminho do arquivo e os critérios de aceitação em resumo. Pergunte se está fechado **antes** de seguir pro build — uma spec errada propaga erro por todo o loop.

## Regras
- **Critérios mensuráveis**, nunca subjetivos. Se não dá pra um revisor cético marcar pass/fail só com o diff, reescreva.
- 3 a 8 critérios é o ponto ideal. Menos costuma estar vago; muito mais, quebre em specs menores.
- A spec é a **fonte da verdade** que `/loop-build` e `/loop-review` compartilham. Tudo aponta pra ela.
- **Ponytail primeiro, sempre.** Spec que ignora o que já existe está definindo retrabalho.

## Próximo passo
Depois de aprovada: `/loop-build` (ou `/loop-run` pra rodar o ciclo inteiro automático).
