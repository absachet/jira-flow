---
description: Lista as tarefas abertas (qualquer status que não seja Done — "To Do", "Reopened", etc.) atribuídas ao usuário na sprint ativa do Jira, deixa o usuário escolher qual começar, transiciona para "In Progress", atualiza a branch base e cria branch com naming `<tipo>/<key>`, e gera um plano de implementação. Use ao iniciar uma nova tarefa.
disable-model-invocation: true
---

# Next Task

Lista tarefas abertas do usuário no Jira, deixa ele escolher qual começar, prepara o ambiente local e propõe um plano de implementação.

## Pré-requisitos

- Working directory atual deve ser um repositório git
- Working tree deve estar limpa (sem mudanças não commitadas) — se não estiver, abortar e pedir ao usuário para commitar/stashear primeiro
- MCP Atlassian conectado (ferramentas `mcp__atlassian__*` disponíveis)

## Passo 0: Carregar configuração

Ler `.claude/jira-config.json` do working directory atual. O arquivo define quais valores usar em vez de hardcodes (project key, branch base, mapeamento de tipos, etc.).

Se o arquivo **não existir**:

1. Avisar o usuário que é a primeira execução neste repo e que será criado um config local.
2. Perguntar via `AskUserQuestion` (uma pergunta por vez):
   - **projectKey** (JQL — ex: `"ISA 2.0"`, `"PROJ"`) — obrigatório
   - **targetBranch** — opções: `develop`, `main`, `master`, **Outro** (digitar)
   - **siteHint** — string para desempate quando há múltiplos cloudIds. Opções: pedir digitação ou **Pular** (deixar `null`)
3. Escrever `.claude/jira-config.json` com os valores acima + defaults:
   ```json
   {
     "projectKey": "<resposta>",
     "targetBranch": "<resposta>",
     "siteHint": "<resposta-ou-null>",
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
4. Avisar que o arquivo pode ser editado depois para customizar tipos e transições.

Se o arquivo existir mas estiver malformado, reportar e abortar.

Daqui em diante, valores entre `<>` referenciam campos da config.

## Passo 1: Descobrir cloudId

Chame `mcp__atlassian__getAccessibleAtlassianResources` e armazene o `id` (cloudId). Se houver mais de um:
- Se `<siteHint>` estiver definido, escolher aquele cuja URL ou nome contenha `<siteHint>` (case-insensitive)
- Se ainda houver ambiguidade (ou `siteHint` for null), usar `AskUserQuestion` para o usuário escolher

## Passo 2: Listar tarefas abertas atribuídas ao usuário

Use `mcp__atlassian__searchJiraIssuesUsingJql` com:
- `cloudId`: o id do passo 1
- `jql`: `project = "<projectKey>" AND sprint in openSprints() AND assignee = currentUser() AND statusCategory != Done ORDER BY status ASC, Rank ASC`
- `fields`: `["summary", "issuetype", "status", "priority"]`
- limite: 20

`statusCategory != Done` captura qualquer status "aberto" — `To Do`, `Reopened`, `In Progress`, `In Review`, etc. — em vez de só `To Do`.

Se nenhum resultado, perguntar via `AskUserQuestion` se quer:
- **Ver tarefas do board** — refazer a query removendo `assignee = currentUser()`
- **Cancelar**

Se ainda não houver, parar e informar que não há tarefas abertas na sprint ativa.

## Passo 3: Apresentar lista e escolher tarefa

Mostrar em markdown:

```
## Tarefas abertas (<N>)

1. **<KEY>** [<status>] (<priority>) — <summary>
2. **<KEY>** [<status>] (<priority>) — <summary>
...
```

Use `AskUserQuestion` — header "Tarefa", question "Qual tarefa começar?":
- Uma opção por tarefa (até 4 — label = key, description = `[<status>] <summary truncado>`)
- Se houver mais de 4 tarefas, adicionar opção **Outra** — usuário digita a key manualmente (ex: `ADA-616`)
- **Cancelar** — abortar

Validar que a key digitada corresponde a uma tarefa da lista do Passo 2; se não, perguntar de novo.

Guardar a tarefa escolhida como `<task>`.

## Passo 4: Carregar detalhes completos

Use `mcp__atlassian__getJiraIssue` com `issueIdOrKey = <task.key>` e `fields` incluindo `summary`, `description`, `issuetype`, `status`, `priority`, `comment` para garantir que comentários venham completos.

## Passo 5: Apresentar a tarefa ao usuário

Formate em markdown:

```
## <KEY>: <summary>
**Tipo:** <issuetype.name> · **Status:** <status.name> · **Prioridade:** <priority.name>

### Descrição
<description renderizada em texto>

### Comentários (<N>)
- **<autor>** (<data>): <body>
- ...
```

Se não houver comentários, omitir a seção.

## Passo 6: Validar issue type e mapear para tipo de branch

Procurar a chave de `<issuetype.name>` em `<issueTypes>` (case-insensitive na chave).

- Se a entrada tiver `skipBranch: true` → **não criar branch**. Apresentar a tarefa, mas avisar que esse tipo não envolve código. Pular para Passo 10 (plano) e parar antes do git checkout.
- Se a entrada tiver `branchPrefix` → usar esse valor como `<tipo>` da branch.
- Se o issue type não estiver mapeado → perguntar ao usuário qual prefixo usar (oferecer todos os `branchPrefix` da config + opção "Outro" + "Pular branch").

## Passo 7: Confirmar com o usuário

Use `AskUserQuestion` — header "Iniciar tarefa", question "Começar trabalho nesta tarefa?":
- **Sim, iniciar** — transicionar status (se necessário), atualizar branch base, criar branch
- **Apenas exibir** — mostrar plano sem mudar status nem criar branch
- **Voltar à lista** — voltar ao Passo 3 e escolher outra tarefa
- **Cancelar** — abortar

## Passo 8: Transicionar para `<transitions.start>`

Se `<task.status.name>` já for `<transitions.start>` (case-insensitive), pular este passo — a tarefa já está no status alvo (ex: usuário escolheu uma tarefa que já estava In Progress).

Caso contrário:
1. `mcp__atlassian__getTransitionsForJiraIssue` com `cloudId` e `issueIdOrKey = <task.key>`
2. Encontrar a transição cujo `name` (case-insensitive) seja `<transitions.start>` ou que leve a esse status
3. Aplicar com `mcp__atlassian__transitionJiraIssue` passando `cloudId`, `issueIdOrKey` e `transitionId`

Se a transição não existir nas opções disponíveis, avisar o usuário e perguntar se quer continuar mesmo assim (sem transicionar).

## Passo 9: Atualizar branch base e criar branch

Branch name: `<tipo>/<key-em-lowercase>` — ex: se `<tipo>` for `feature` e a key `ADA-616`, a branch é `feature/ada-616`.

Executar:
```bash
git fetch origin
git checkout <targetBranch>
git pull origin <targetBranch>
git checkout -b <tipo>/<key-lowercase>
```

Se `git pull` falhar (conflitos, divergências), abortar e reportar para o usuário resolver manualmente.
Se a branch já existir, perguntar via `AskUserQuestion`: usar a existente (`git checkout`), criar com sufixo (`-2`, `-3`...), ou cancelar.

## Passo 10: Gerar plano de implementação

Com base na descrição + comentários da tarefa, gere um plano em 3-7 passos concretos. Cada passo deve referenciar arquivos/módulos do repositório quando possível (use Glob/Grep para localizar áreas relevantes do código antes de escrever o plano).

Formato:

```
## Plano de Implementação — <KEY>

1. <passo 1 com referências de arquivo/módulo>
2. <passo 2>
3. ...

### Pontos de atenção
- <riscos, dependências, decisões a tomar>
```

## Passo 11: Reportar e próximo passo

Resumo final:
- Branch criada: `<branch>` (a partir de `<targetBranch>` atualizado)
- Status Jira: `<transitions.start>` (ou "já estava nesse status" se Passo 8 foi pulado)
- Plano apresentado acima

Sugerir: "Quando terminar a implementação, use `/jira-flow:commit` para commitar e depois `/jira-flow:pr` para abrir o PR."

## Importante

- Nunca fazer push automaticamente nesta skill — apenas trabalho local
- Se o working tree estiver sujo no início, abortar antes de qualquer mudança
- Sempre puxar `<targetBranch>` atualizado antes de criar a nova branch
