# jira-flow

Plugin do Claude Code que automatiza o fluxo Jira → branch → commit → code review → PR. Originalmente criado para o projeto **ISA 2.0** (chave `ADA`) na Audaces, agora genérico — funciona em qualquer repositório com um arquivo `.claude/jira-config.json` apontando para o projeto Jira correspondente.

## Skills

| Skill | Comando | O que faz |
|---|---|---|
| Next Task | `/jira-flow:next-task` | Lista as tarefas abertas (não-Done — `To Do`, `Reopened`, etc.) da sprint ativa atribuídas a você, deixa você escolher qual começar, transiciona para "In Progress" (se já não estiver), atualiza a branch base e cria branch `<tipo>/<key>`, e gera plano de implementação. |
| Estimate | `/jira-flow:estimate` | Lista tarefas abertas atribuídas a você que ainda não têm estimativa (story points ou original estimate em branco), deixa escolher uma, propõe uma estimativa baseada no conteúdo do ticket e grava no campo configurado. Na primeira execução, pergunta qual campo usar e como ele é medido (horas direto ou story points com horas/SP). |
| Commit | `/jira-flow:commit` | Gera mensagem de commit convencional incluindo o ticket-id da branch e commita localmente (sem push). |
| Code Review | `/jira-flow:code-review` | Wrapper para `/optimus:code-review` (requer plugin optimus-claude instalado). |
| PR | `/jira-flow:pr` | Faz push, abre PR no GitHub com base configurada, pergunta o reviewer com base nos PRs recentes do repo, transiciona o ticket para o status de review e comenta o link do PR no ticket. Se já existir um PR aberto para a branch, apenas empurra os novos commits (o GitHub atualiza o PR automaticamente). |
| Merged | `/jira-flow:merged` | Verifica se o PR do ticket atual foi mergeado e, em caso positivo, lista as transições disponíveis no Jira e move o ticket para o status escolhido. Não faz push, commit ou alteração no repo. |

## Pré-requisitos

- **MCP Atlassian** conectado no Claude Code (ferramentas `mcp__atlassian__*` disponíveis)
- **GitHub CLI** (`gh`) instalado e autenticado (`gh auth login`)
- Plugin **optimus-claude** instalado (apenas para `/jira-flow:code-review`)

## Configuração por repositório

As skills leem `.claude/jira-config.json` no diretório onde estão sendo executadas. Na primeira execução de `/jira-flow:next-task`, se o arquivo não existir, ele é criado interativamente (você responde projectKey, targetBranch e siteHint).

### Exemplo — projeto ISA 2.0 (Audaces)

`.claude/jira-config.json` no repo `audaces-automacao/ada`:

```json
{
  "projectKey": "ISA 2.0",
  "targetBranch": "develop",
  "siteHint": "audaces",
  "issueTypes": {
    "Story":         { "branchPrefix": "feature", "commitType": "feat" },
    "Task":          { "branchPrefix": "task",    "commitType": "chore" },
    "Bug":           { "branchPrefix": "fix",     "commitType": "fix" },
    "Investigation": { "skipBranch": true }
  },
  "transitions": {
    "start":  "In Progress",
    "review": "Code Review"
  }
}
```

### Exemplo — outro projeto

```json
{
  "projectKey": "PROJ",
  "targetBranch": "main",
  "siteHint": null,
  "issueTypes": {
    "Story":   { "branchPrefix": "feature", "commitType": "feat" },
    "Task":    { "branchPrefix": "chore",   "commitType": "chore" },
    "Bug":     { "branchPrefix": "fix",     "commitType": "fix" },
    "Spike":   { "skipBranch": true }
  },
  "transitions": {
    "start":  "In Progress",
    "review": "In Review"
  }
}
```

### Campos

| Campo | Tipo | Descrição |
|---|---|---|
| `projectKey` | string | Valor usado em JQL como `project = "<projectKey>"`. Aceita key (`PROJ`) ou nome (`"ISA 2.0"`). |
| `targetBranch` | string | Branch base para criar nova branch e abrir PR (ex: `develop`, `main`). |
| `siteHint` | string \| null | Quando há múltiplos cloudIds Atlassian acessíveis, escolhe o que tem essa string na URL/nome (case-insensitive). `null` força perguntar ao usuário. |
| `issueTypes` | object | Mapa de Jira issue type → `{ branchPrefix, commitType, skipBranch }`. `skipBranch: true` faz a skill apresentar a tarefa sem criar branch (útil para Investigation/Spike). |
| `transitions.start` | string | Nome da transição/status que `next-task` aplica ao iniciar (ex: `"In Progress"`). |
| `transitions.review` | string | Nome da transição/status que `pr` aplica ao abrir PR (ex: `"Code Review"`, `"In Review"`). |

Branch naming: `<branchPrefix>/<key-em-lowercase>`. Ex: para Jira issue `ADA-616` do tipo Story, a branch é `feature/ada-616`.

### Bloco `estimation` (opcional — usado por `/jira-flow:estimate`)

Adicionado interativamente na primeira execução de `/jira-flow:estimate`. Define qual campo do Jira recebe a estimativa e como ela é medida.

Story Points (custom field — Jira default geralmente é `customfield_10016`):

```json
"estimation": {
  "field": "Story Points",
  "fieldId": "customfield_10016",
  "unit": "storyPoints",
  "hoursPerStoryPoint": 4
}
```

Original Estimate (campo nativo de tempo):

```json
"estimation": {
  "field": "Original Estimate",
  "fieldId": "timetracking.originalEstimate",
  "unit": "hours"
}
```

Custom field numérico em horas:

```json
"estimation": {
  "field": "Estimativa (h)",
  "fieldId": "customfield_10042",
  "unit": "hours"
}
```

| Campo | Descrição |
|---|---|
| `field` | Nome de exibição (informativo, usado em logs/JQL). |
| `fieldId` | Id real do campo. Use `timetracking.originalEstimate` para Original Estimate, ou o `customfield_*` para campos customizados. |
| `unit` | `"hours"` (grava direto em horas) ou `"storyPoints"` (estimativa em horas é convertida para SP). |
| `hoursPerStoryPoint` | Apenas quando `unit == "storyPoints"`. Razão usada para converter horas → SP (com arredondamento para Fibonacci). |

## Instalação

```
/plugin marketplace add https://github.com/absachet/jira-flow.git
/plugin install jira-flow@jira-flow
```

Depois reinicie o Claude Code (ou rode `/plugin reload`) para que as skills apareçam.

## Fluxo recomendado

```
/jira-flow:estimate           # (refinamento) estima tarefas que ainda não têm story points / original estimate
/jira-flow:next-task          # lista tarefas abertas, escolhe uma, cria branch, gera plano
# ... implementa ...
/jira-flow:commit             # commita local
/jira-flow:code-review        # revisa antes de abrir PR (opcional mas recomendado)
/jira-flow:pr                 # abre PR e atualiza Jira (ou re-push se PR já existe)
# ... aguarda merge ...
/jira-flow:merged             # após merge: move o ticket para o status final escolhido
```

## Notas

- Todas as skills têm `disable-model-invocation: true` — só rodam quando você invocar explicitamente.
- Nenhuma skill faz force push, `--no-verify`, ou amend de commits existentes.
- Skills nunca commitam arquivos sensíveis (`.env`, `*.key`, etc.) mesmo que estejam staged.
- A skill `pr` não usa reviewer fixo — ela lista os PRs recentes (`gh pr list --state all --limit 20`), agrega os reviewers mais frequentes e pergunta qual usar.
