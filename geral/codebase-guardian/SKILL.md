---
name: codebase-guardian
description: >
  Audit swarm: varre o projeto em busca das classes de bug recorrentes (config/.env corrompido,
  auth/RLS/privesc, corridas de dinheiro read-then-mutate, gotchas de PostgREST, open-redirect,
  page-break de PDF, hooks quebrados) com CAUSA-RAIZ rigorosa (nunca chute) e verificação
  adversarial. Fan-out de um agente por classe → síntese ranqueada por severidade.
  Use quando: "/codebase-guardian", "audita o código", "audit swarm", "roda a guarda",
  "varre bugs", "revisão de segurança do projeto", "o que pode quebrar em prod".
user-invocable: true
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - Agent
  - Workflow
---

# Skill: codebase-guardian (audit swarm)

Ao ativar, anuncie: **"Usando codebase-guardian — audit swarm com causa-raiz e verificação adversarial."**

Varredura sistemática do projeto pelas **classes de bug que mais reincidem**. Regra de ouro: **auditar antes de afirmar** — toda suspeita tem que virar causa-raiz reproduzível (arquivo:linha + cenário concreto). **Chute-primeiro é proibido.**

> Os exemplos de stack abaixo (Next, Supabase, PostgREST, RLS, `.env`) são **ilustrativos** — representam padrões comuns de cada classe de bug. Traduza cada lente para as tecnologias do seu projeto; a metodologia vale em qualquer stack.

## Como roda (fan-out → causa-raiz → verify → síntese)

Prefira o **Workflow** (fan-out + verify adversarial num passo). Sem ele, dispare um `Agent` por lente em paralelo (`run_in_background`). Cada lente:
1. **Escaneia** só a sua classe (Grep/Read/Bash), lista candidatos.
2. **Causa-raiz** de cada candidato: por que falha, com cenário concreto (inputs/estado → resultado errado). Sem cenário reproduzível → descarta (não reporta ruído).
3. Devolve achados estruturados (severidade crítico/alto/médio/baixo + arquivo:linha + correção mínima).

Depois: **um verificador fresco** tenta REFUTAR cada achado alto/crítico (verificação adversarial). Sobrevive só o que é real. Síntese final ranqueada por severidade, 0 falsos-positivos.

Escale ao tamanho: varredura rápida = 1-2 lentes nos arquivos mudados; auditoria full = todas as lentes no projeto.

## As lentes (classes de bug recorrentes)

1. **Config / secrets**
   - Valor de `.env`/`.env.local` (ou equivalente) com **comentário inline, aspas, char sobrando ou corrupção** (o clássico "Invalid API key"). Grep por `=.*#`, aspas desbalanceadas, espaço no fim.
   - Segredo exposto ao cliente/bundle público (ex.: prefixos tipo `NEXT_PUBLIC_*`) que deveria ser server-only (service-role, chaves de API, secrets de webhook). Credencial hardcoded no código.

2. **Auth / RLS / multi-tenant**
   - **Escalada de privilégio**: policy de UPDATE com `id = auth.uid()` sem travar coluna → usuário muda a própria coluna privilegiada (ex.: `role`/`tenant_id`/`plano`) via API. Exige trigger/coluna protegida.
   - **Coluna de tenant faltando** (ex.: `tenant_id`) em insert/upsert de tabela multi-tenant (RLS RESTRICTIVE rejeita silenciosamente).
   - **Client privilegiado (service-role/admin)** em tela do app vazando cross-tenant (deveria usar o client do usuário + RLS, ou o helper de auth que resolve o tenant do usuário logado).
   - Chamadas de API admin do provedor de auth que voltam vazio em prod (ler do banco/view em vez da API admin quando ela é frágil).

3. **Dinheiro / máquina de estado (corrida)**
   - **Read-then-mutate**: ler status em código e depois mutar por id sem a condição de status **na própria mutação** (ex.: `WHERE status = ...`), abrindo janela pra alterar registro já liquidado (recebido/pago).
   - Idempotência só em app-code sem UNIQUE/trava condicional no banco → double-spend / geração duplicada.

4. **Banco / ORM / API de dados (gotchas)**
   - **Embed/join com FK ambígua** (2+ FKs pra mesma tabela) sem hint explícito → erro em runtime (ex.: PGRST201 no PostgREST).
   - **Contagem/agregação no cliente** buscando linhas cruas (muitas APIs truncam em um cap, ex.: 1000). Agregue no banco (view/RPC/count).
   - Migration com **prefixo/versão fora do padrão** (colisão de versão, pula migration).

5. **Frontend / redirect / PDF**
   - **Open-redirect**: `redirect(param)` sem validar que começa com `/` e não `//`.
   - **`break-inside: avoid`** em seção inteira de PDF → buraco de paginação.
   - XSS / injeção de HTML sem sanitização (ex.: `dangerouslySetInnerHTML`).

6. **Hooks / harness**
   - Hook em `settings.json` quebrado, comando inexistente, ou que trava o início de sessão. PreCompact/SessionStart com erro.

## Saída
Relatório conciso ranqueado por severidade. Para cada achado real: **arquivo:linha · cenário de falha · correção mínima**. Se está tudo limpo, diga "0 achados" — não invente problema pra parecer útil. **Nunca** propor fix sem a causa-raiz demonstrada.

## Regras
- **Auditar > chutar.** Nenhuma causa-raiz sem evidência (grep/leitura/repro).
- **Verificação adversarial** dos achados sérios antes de reportar — mata falso-positivo.
- **A menor correção possível**: a que fecha o furo, sem refatorar o mundo.
- Não altere código na varredura — só reporte. Corrigir é passo seguinte (com OK do usuário).
