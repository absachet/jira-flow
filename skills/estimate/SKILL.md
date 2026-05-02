---
description: Lista tarefas abertas do usuário no Jira que ainda não têm estimativa (story points ou original estimate em branco), deixa o usuário escolher uma, propõe uma estimativa baseada na descrição/comentários e grava no campo configurado. Na primeira execução, pergunta qual campo usar para estimativa e como ele é medido (horas direto ou story points com horas/SP).
disable-model-invocation: true
---

# Estimate

Lista tarefas não estimadas do usuário, propõe uma estimativa baseada no conteúdo da tarefa e grava no campo configurado.

## Pré-requisitos

- MCP Atlassian conectado (ferramentas `mcp__atlassian__*` disponíveis)
- `.claude/jira-config.json` existente — se não existir, instruir o usuário a rodar `/jira-flow:next-task` primeiro (ele cria o config base) e abortar.

## Passo 0: Carregar configuração e bloco `estimation`

Ler `.claude/jira-config.json` do working directory atual. Os campos relevantes:
- `<projectKey>`, `<siteHint>` — herdados das outras skills
- `<estimation>` — bloco específico desta skill

Se o arquivo não existir ou estiver malformado, abortar como descrito acima.

### Bloco `estimation` ausente — primeira execução

Se a chave `estimation` não estiver presente no JSON, é a primeira execução desta skill. Avisar o usuário e configurar interativamente via `AskUserQuestion` (uma pergunta por vez):

1. **Qual campo usar para estimativa?** Opções:
   - **Story Points** — campo customizado padrão do Jira (`customfield_10016` na maioria das instâncias, mas pode variar)
   - **Original Estimate** — campo nativo de tempo (`timetracking.originalEstimate`)
   - **Outro custom field** — usuário digita o `id` (ex: `customfield_10042`) e o nome de exibição

2. **Como o campo é medido?** Opções:
   - **Horas** — a estimativa em horas vai direto para o campo (ex: Original Estimate em `Xh`, ou um custom field numérico em horas)
   - **Story Points** — a estimativa em horas é convertida para SP usando uma razão. Pedir em seguida: **Quantas horas equivalem a 1 story point?** (sugerir digitação numérica — ex: `4`, `8`)

3. Para o `id` do campo Story Points, se o usuário escolheu Story Points mas não souber o id: usar `mcp__atlassian__getJiraIssueTypeMetaWithFields` (ou pedir para o usuário pegar em uma issue existente via `mcp__atlassian__getJiraIssue` com `fields=["*all"]`) para descobrir o `customfield_*` cujo nome é "Story Points" / "Story point estimate". Confirmar com o usuário antes de salvar.

4. Escrever o bloco no `.claude/jira-config.json` (preservar todo o resto do arquivo). Formatos:

Story Points (Jira customfield):
```json
"estimation": {
  "field": "Story Points",
  "fieldId": "customfield_10016",
  "unit": "storyPoints",
  "hoursPerStoryPoint": 4
}
```

Original Estimate (campo nativo):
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

5. Avisar que o bloco pode ser editado depois (ex: ajustar `hoursPerStoryPoint`).

Se o bloco existir mas faltar campos obrigatórios, reportar o que está faltando e abortar.

## Passo 1: Descobrir cloudId

Mesma lógica do `next-task`:
- `mcp__atlassian__getAccessibleAtlassianResources`
- Se múltiplos, usar `<siteHint>` para desempate; se ainda ambíguo, perguntar ao usuário.

## Passo 2: Listar tarefas não estimadas atribuídas ao usuário

Construir o JQL conforme `<estimation.fieldId>`:

- Se `fieldId == "timetracking.originalEstimate"`: condição é `originalEstimate is EMPTY`
- Se `fieldId` começar com `customfield_`: condição é `"<fieldName>" is EMPTY` — usar o nome configurado em `<estimation.field>` entre aspas (Jira aceita o nome do campo no JQL desde que entre aspas)

JQL final:
```
project = "<projectKey>" AND assignee = currentUser() AND statusCategory != Done AND <condição-empty> ORDER BY priority DESC, created ASC
```

Chamar `mcp__atlassian__searchJiraIssuesUsingJql` com:
- `cloudId`
- `jql`: o construído acima
- `fields`: `["summary", "issuetype", "status", "priority", "<estimation.fieldId-base>"]` — para `timetracking.originalEstimate` usar `"timetracking"`; para custom field, usar o id direto.
- limite: 30

Se nenhum resultado, informar que não há tarefas não estimadas atribuídas ao usuário e parar (sucesso — não há nada a fazer).

## Passo 3: Apresentar lista e escolher tarefa

Formato:

```
## Tarefas não estimadas (<N>)

1. **<KEY>** [<status>] (<priority>) — <summary>
2. ...
```

Use `AskUserQuestion` — header "Estimar", question "Qual tarefa estimar?":
- Uma opção por tarefa (até 4 — label = key, description = `[<status>] <summary truncado>`)
- Se houver mais de 4, adicionar **Outra** (usuário digita a key) e validar contra a lista.
- **Cancelar** — abortar

Guardar como `<task>`.

## Passo 4: Carregar detalhes completos

`mcp__atlassian__getJiraIssue` com `issueIdOrKey = <task.key>` e `fields = ["summary", "description", "issuetype", "status", "priority", "comment", "<estimation.fieldId-base>"]`.

Confirmar que o campo de estimativa está realmente vazio — se já tiver valor, avisar o usuário e perguntar se quer **sobrescrever** ou **escolher outra**.

## Passo 5: Apresentar a tarefa

```
## <KEY>: <summary>
**Tipo:** <issuetype.name> · **Status:** <status.name> · **Prioridade:** <priority.name>

### Descrição
<description>

### Comentários (<N>)
- **<autor>** (<data>): <body>
```

Se não houver comentários, omitir a seção. Se a descrição estiver vazia, avisar — estimativa será baseada apenas no summary e o usuário deve revisar com cuidado.

## Passo 6: Propor estimativa

Analisar o conteúdo (summary + description + comentários) e propor uma estimativa **em horas** com justificativa breve. Considerar:

- Escopo aparente (quantos arquivos/módulos, complexidade)
- Tipo de tarefa (`<issuetype.name>` — Bug tende a ser menor que Story; Investigation pode ser uma faixa)
- Sinais explícitos no texto ("simples ajuste", "refactor grande", "envolve banco")
- Se o repositório atual é o do projeto (ex: skill rodando dentro do repo correspondente), pode usar Glob/Grep para localizar arquivos mencionados no ticket e refinar a estimativa. Se não souber, ser conservador.

Formato da proposta:

```
## Estimativa proposta

**Horas:** <N>h
**Justificativa:** <2-4 frases explicando o raciocínio>

<se unit == "storyPoints">
**Conversão:** <N>h ÷ <hoursPerStoryPoint>h/SP = **<SP> SP** (arredondado para o valor da escala — ver regra abaixo)
</se>
```

### Regra de arredondamento para Story Points

Story points não são contínuos — equipes geralmente usam Fibonacci (`1, 2, 3, 5, 8, 13, 21`) ou a sequência simples (`1, 2, 3, 5, 8`). Arredondar o resultado da divisão para o valor **mais próximo na escala Fibonacci**, com mínimo de 1. Se ficar acima de 13, sugerir quebrar a tarefa em subtarefas e perguntar via `AskUserQuestion` se quer continuar com a estimativa grande ou cancelar para refinar primeiro.

## Passo 7: Confirmar com o usuário

Use `AskUserQuestion` — header "Estimativa", question "Aplicar esta estimativa?":
- **Aplicar** — gravar no campo
- **Ajustar valor** — usuário digita as horas que quer; recalcular conversão (se aplicável) e voltar ao Passo 7
- **Cancelar** — abortar sem mudar nada

## Passo 8: Gravar no Jira

Usar `mcp__atlassian__editJiraIssue` com `cloudId` e `issueIdOrKey = <task.key>`. Formato do payload `fields` depende do `fieldId`:

- **`timetracking.originalEstimate`** (Original Estimate):
  ```json
  { "timetracking": { "originalEstimate": "<N>h" } }
  ```
  Usar string no formato Jira: `"4h"`, `"1d 4h"`, etc. (Jira usa 1d = 8h por padrão, mas escrever em horas direto é mais previsível).

- **`customfield_*` numérico** (Story Points ou custom em horas):
  ```json
  { "<fieldId>": <número> }
  ```
  Number, não string.

Se a chamada falhar com `Field 'X' cannot be set`, pode ser que o screen do issue type não tenha o campo. Reportar o erro ao usuário com sugestão de adicionar o campo ao screen ou ajustar `<estimation.fieldId>` na config.

## Passo 9: Reportar

```
✅ <KEY> estimada: <valor> <unidade>
   Campo: <estimation.field>
   <link para a issue se possível>
```

Sugerir: "Quer estimar mais alguma? Rode `/jira-flow:estimate` de novo."

## Importante

- **Nunca** sobrescrever uma estimativa existente sem confirmar explicitamente com o usuário (Passo 4).
- A estimativa é uma sugestão — o usuário sempre tem a opção de ajustar antes de aplicar.
- Se o repositório local não for do projeto Jira correspondente, não tentar inferir do código — basear apenas no texto da tarefa.
- Não logar estimativas em comentários da issue automaticamente — só atualizar o campo.
