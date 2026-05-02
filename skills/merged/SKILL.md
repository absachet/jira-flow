---
description: Verifica se o PR do ticket Jira atual foi mergeado e, em caso positivo, transiciona o ticket para um status escolhido pelo usuário (entre as transições disponíveis no Jira). Extrai o ticket-id do nome da branch (ex: feature/ada-616 → ADA-616) ou pergunta ao usuário se a branch não seguir esse padrão.
disable-model-invocation: true
---

# Merged

Verifica se o PR foi mergeado e move o ticket Jira para um status escolhido pelo usuário entre as transições disponíveis. Não faz commit, push ou alteração no repo.

## Passo 0: Carregar configuração

Ler `.claude/jira-config.json` do working directory atual. O único campo relevante para esta skill é:
- `<siteHint>` — desempate quando há múltiplos cloudIds

Se o arquivo não existir, instruir o usuário a rodar `/jira-flow:next-task` (ele cria o config) ou criar manualmente. Daí abortar.

Se o arquivo existir mas estiver malformado, reportar e abortar.

## Passo 1: Pré-requisitos

Verificar:
- `gh --version` retorna sucesso (GitHub CLI instalado)
- `gh auth status` retorna autenticado — se não, parar e instruir `gh auth login`
- Working directory é git repo

## Passo 2: Identificar ticket-id

Tentar extrair `<ticket-id>` em uppercase a partir da branch atual no padrão `<prefix>/<key>` onde `<key>` é `[a-z]+-[0-9]+` (ex: `feature/ada-616` → `ADA-616`).

Se a branch não seguir o padrão (ex: usuário já voltou para `develop`/`main`/`master` após o merge), perguntar via `AskUserQuestion` — header "Ticket", question "Qual ticket Jira foi mergeado?":
- **Digitar ticket-id** — usuário fornece manualmente (ex: `ADA-616`)
- **Cancelar** — abortar

Validar que o ticket-id digitado segue o formato `[A-Z]+-[0-9]+`.

## Passo 3: Encontrar PR e verificar estado de merge

**Caso A — branch atual segue o padrão `<prefix>/<key>`:**

```bash
gh pr view --json url,state,mergedAt,number,title 2>/dev/null
```

**Caso B — ticket-id veio do usuário (ou Caso A não retornou nada):**

```bash
gh pr list --state all --search "<ticket-id> in:title" --json url,state,mergedAt,number,title --limit 5
```

Casos do retorno:
- **Nenhum PR encontrado** → reportar e abortar.
- **Múltiplos PRs encontrados** (apenas no Caso B) → mostrar lista (`#<number> [<state>] — <title>`) e pedir escolha via `AskUserQuestion`. Se mais de 4 resultados, adicionar opção **Outro** para o usuário digitar o número do PR.
- **PR único:**
  - `state = MERGED` → seguir para Passo 4.
  - `state = OPEN` → reportar que o PR ainda está aberto e abortar. Sugerir esperar o merge ou usar `/jira-flow:pr` se ainda não houve transição para review.
  - `state = CLOSED` (sem `mergedAt`) → reportar que o PR foi fechado sem merge e perguntar via `AskUserQuestion` se quer transicionar mesmo assim ou cancelar.

Capturar `<URL-do-PR>` e `<merged-at>` para o relatório final.

## Passo 4: Resolver cloudId

Chamar `mcp__atlassian__getAccessibleAtlassianResources` → obter `cloudId`. Se houver múltiplos e `<siteHint>` estiver definido, preferir o que contém `<siteHint>` (case-insensitive); senão `AskUserQuestion`.

## Passo 5: Carregar status atual e transições disponíveis

1. `mcp__atlassian__getJiraIssue` com `issueIdOrKey = <ticket-id>` e `fields = ["summary", "status"]`. Capturar `<summary>` e `<status-atual>`.
2. `mcp__atlassian__getTransitionsForJiraIssue` com `cloudId` e `issueIdOrKey = <ticket-id>` para listar transições disponíveis a partir do status atual.

Se não houver transições disponíveis, reportar e abortar — o ticket pode estar num status terminal ou sem fluxo configurado.

## Passo 6: Escolher status alvo

Apresentar contexto:

```
**<ticket-id>** — <summary>
Status atual: <status-atual>
PR: <URL-do-PR> (mergeado em <merged-at>)
```

Use `AskUserQuestion` — header "Status", question "Para qual status mover o ticket?":
- Uma opção por transição disponível (até 4 — label = nome do status alvo `to.name`, description = nome da transição se diferente do status alvo)
- Se houver mais de 4 transições, adicionar **Outra** — usuário digita o nome da transição manualmente
- **Cancelar** — abortar sem transicionar

Validar que a escolha corresponde a uma transição da lista do Passo 5; se não, perguntar de novo.

Guardar a transição escolhida como `<transition>`.

## Passo 7: Aplicar transição

Use `mcp__atlassian__transitionJiraIssue` com:
- `cloudId`: do Passo 4
- `issueIdOrKey`: `<ticket-id>`
- `transition`: `{ id: <transition.id> }`

Se falhar, reportar o erro e abortar.

## Passo 8: Reportar

Resumo final:
- **Ticket:** `<ticket-id>` movido de `<status-atual>` para `<status-novo>`
- **PR:** `<URL-do-PR>` (mergeado em `<merged-at>`)

## Importante

- Esta skill **não** faz push, commit, ou qualquer alteração no repo — é apenas leitura do GitHub + transição no Jira.
- Não comenta no ticket; assume que o fluxo do `/jira-flow:pr` já adicionou o link do PR. Se quiser comentar manualmente sobre o merge, faça depois.
- Não tenta deletar a branch local nem remota — fica a critério do usuário.
