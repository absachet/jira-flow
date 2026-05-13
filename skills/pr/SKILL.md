---
description: Cria pull request no GitHub apontando para a branch base configurada, pergunta ao usuário qual reviewer usar (baseado em PRs recentes), transiciona o ticket Jira para o status de review configurado e posta o link do PR como comentário no ticket. Extrai o ticket-id do nome da branch (ex: feature/ada-616 → ADA-616).
disable-model-invocation: true
---

# PR

Cria pull request no GitHub do branch atual, pergunta o reviewer ao usuário (com base em PRs recentes), e atualiza o ticket Jira com link do PR + transição para o status de review.

## Passo 0: Carregar configuração

Ler `.claude/jira-config.json` do working directory atual. Os campos relevantes para esta skill:
- `<targetBranch>` — branch base do PR
- `<siteHint>` — desempate quando há múltiplos cloudIds
- `<transitions.review>` — nome da transição/status de revisão (ex: `"Code Review"`)

Se o arquivo não existir, instruir o usuário a rodar `/jira-flow:next-task` (ele cria o config) ou criar manualmente. Daí abortar.

Se o arquivo existir mas estiver malformado, reportar e abortar.

## Passo 1: Pré-requisitos

Verificar:
- `gh --version` retorna sucesso (GitHub CLI instalado)
- `gh auth status` retorna autenticado — se não, parar e instruir `gh auth login`
- Working directory é git repo
- Branch atual ≠ `<targetBranch>` / `main` / `master`
- Branch atual segue padrão `<prefix>/<key>` onde `<key>` é `[a-z]+-[0-9]+` — caso contrário, perguntar via `AskUserQuestion` se quer continuar (e qual ticket-id usar) ou cancelar

Extrair `<ticket-id>` em uppercase a partir da `<key>` (ex: `ada-616` → `ADA-616`).

## Passo 2: Verificar commits ahead e push

```bash
git fetch origin <targetBranch>
git log --oneline origin/<targetBranch>..HEAD
```

- Se 0 commits ahead → parar e informar que não há nada para revisar.
- Se há commits ahead, verificar se o branch local tem upstream e está sincronizado:

```bash
git status -sb
```

Se há commits locais não publicados ou nenhum upstream:
```bash
git push -u origin <branch>
```

Reportar o resultado do push.

## Passo 2.5: Verificar se já existe PR para este branch

```bash
gh pr view --json url,state 2>/dev/null
```

- Se o comando falhar (sem PR), seguir normalmente para o Passo 3.
- Se retornar um PR com `state = OPEN`:
  - Capturar `<URL-do-PR>`. Os commits novos já foram pushados no Passo 2 e o GitHub atualiza o PR existente automaticamente.
  - **Pular Passos 3–9.** Para rodar o Passo 10 sem o cloudId do Passo 3, fazer apenas a resolução mínima: chamar `mcp__atlassian__getAccessibleAtlassianResources` + desambiguação por `<siteHint>` (mesma lógica do Passo 3.1).
  - Ir direto para o Passo 10.
  - No Passo 11, indicar explicitamente que o PR já existia (não foi criado um novo) e que apenas os commits foram empurrados. A transição pode ser no-op se o ticket já estava em `<transitions.review>`.
- Se retornar `state = MERGED` ou `CLOSED`, reportar ao usuário e abortar — se foi mergeado, sugerir `/jira-flow:merged` para finalizar o ticket.

## Passo 3: Carregar contexto do Jira

1. `mcp__atlassian__getAccessibleAtlassianResources` → obter `cloudId`. Se houver múltiplos e `<siteHint>` estiver definido, preferir o que contém `<siteHint>` (case-insensitive); senão `AskUserQuestion`.
2. `mcp__atlassian__getJiraIssue` com `issueIdOrKey = <ticket-id>` e `fields` incluindo `summary`, `description`, `issuetype`, `status`
3. Construir a URL do ticket: `<host>/browse/<ticket-id>` — o host vem do recurso retornado em (1) (`url` ou `name`, formato `https://<tenant>.atlassian.net`)

## Passo 4: Coletar diff resumido

```bash
git log --oneline origin/<targetBranch>..HEAD
git diff --stat origin/<targetBranch>...HEAD
```

Capturar lista de commits e estatísticas de arquivos para usar no body do PR.

## Passo 5: Gerar título e body do PR

**Título** (≤ 70 chars): `[<ticket-id>] <summary do Jira>`

Truncar se necessário com `...` no final.

**Body** (markdown):

```markdown
## Ticket
[<ticket-id>](<url-do-jira>) — <summary do Jira>

## Resumo
<2-4 frases descrevendo as mudanças, baseado nos commits e na descrição do Jira>

## Mudanças
- <bullets de alto nível das mudanças, agrupadas por área (frontend/backend/etc.)>

## Como testar
- [ ] <passo 1 baseado em ACs do Jira ou inferido>
- [ ] <passo 2>
- [ ] <passo 3>

## Commits
<lista de `git log --oneline origin/<targetBranch>..HEAD` em formato bullet>
```

Se a descrição do Jira contiver critérios de aceite (ACs) ou checklist, use-os como base para "Como testar".

## Passo 6: Escolher reviewer com base em PRs recentes

1. Listar reviewers dos PRs recentes do repo:

```bash
gh pr list --state all --limit 20 --json number,reviewRequests,reviews,author
```

2. Agregar handles únicos a partir de:
   - `reviewRequests[].login` (reviewers solicitados)
   - `reviews[].author.login` (quem efetivamente revisou)
   - Excluir o autor atual (obter via `gh api user --jq .login`) e bots (`*[bot]`, `dependabot`, etc.)
3. Ordenar por frequência (mais recente / mais comum primeiro) e pegar os top 4.
4. Perguntar via `AskUserQuestion` — header "Reviewer", question "Quem deve revisar este PR?":
   - Uma opção por handle do top 4 (label = handle, description = "X PRs recentes")
   - **Outro** — usuário digita o handle manualmente
   - **Sem reviewer** — criar PR sem reviewer

Se o usuário escolher "Outro", abrir nova `AskUserQuestion` (ou prompt livre) pedindo o handle do GitHub.

Guardar a escolha como `<reviewer>` (pode ser vazio se "Sem reviewer").

Se o `gh pr list` não retornar nenhum PR (repo novo), pular direto para a opção "Outro" / "Sem reviewer".

## Passo 7: Confirmar com usuário

Apresentar título + body + reviewer escolhido. Use `AskUserQuestion` — header "PR", question "Criar pull request?":
- **Criar PR** — prosseguir
- **Editar título/body** — usuário ajusta, voltar ao passo 7
- **Trocar reviewer** — voltar ao passo 6
- **Cancelar**

## Passo 8: Criar o PR

Use heredoc para o body (preserva multilinhas e caracteres especiais). Inclua `--reviewer <reviewer>` apenas se o usuário escolheu um:

```bash
gh pr create \
  --base <targetBranch> \
  --title "<titulo>" \
  --reviewer <reviewer> \
  --body "$(cat <<'EOF'
<body completo>
EOF
)"
```

Capturar a URL do PR retornada pelo comando.

Se o `gh pr create` falhar:
- Se o erro for "reviewer not found" → recriar o PR sem `--reviewer` e avisar o usuário que o handle não foi aceito
- Se for outro erro → reportar e parar

## Passo 9: Comentar no ticket Jira

**Importante:** o MCP **não** converte texto puro em link clicável nem em menção real. Use `contentFormat: "adf"` com nós ADF apropriados.

### 9.1: Resolver `accountId` do reviewer (se houver)

Se houver `<reviewer>`, tentar:

```
mcp__atlassian__lookupJiraAccountId(cloudId, searchString=<reviewer>)
```

- Se retornar **exatamente 1** match → guardar `<accountId>` e `<displayName>` para usar em nó `mention`.
- Se retornar **0 ou múltiplos** → não há menção real; cai para texto `@<reviewer>` (sem notificar). Continuar.

### 9.2: Montar e enviar o comentário

Use `mcp__atlassian__addCommentToJiraIssue` com:
- `cloudId`: do passo 3
- `issueIdOrKey`: `<ticket-id>`
- `contentFormat`: `"adf"`
- `commentBody`: JSON ADF stringificado (veja abaixo)

**Sem reviewer** — `commentBody`:

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "PR aberto: " },
        { "type": "text", "text": "<URL-do-PR>", "marks": [{ "type": "link", "attrs": { "href": "<URL-do-PR>" } }] }
      ]
    }
  ]
}
```

**Com reviewer e `<accountId>` resolvido** — `commentBody`:

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "PR aberto para revisão: " },
        { "type": "text", "text": "<URL-do-PR>", "marks": [{ "type": "link", "attrs": { "href": "<URL-do-PR>" } }] }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "Reviewer: " },
        { "type": "mention", "attrs": { "id": "<accountId>", "text": "@<displayName>" } }
      ]
    }
  ]
}
```

**Com reviewer mas SEM `accountId`** (lookup falhou ou ambíguo) — usar a mesma estrutura acima, mas trocando o nó `mention` por `{ "type": "text", "text": "@<reviewer>" }`. Avisar no resumo final (Passo 11) que a menção ficou só como texto.

Se o comentário falhar, reportar mas não abortar — o PR já foi criado.

## Passo 10: Transicionar para `<transitions.review>`

1. `mcp__atlassian__getTransitionsForJiraIssue` com `cloudId` e `issueIdOrKey`
2. Encontrar a transição cujo nome (case-insensitive) seja `<transitions.review>` ou que leve a esse status
3. Aplicar com `mcp__atlassian__transitionJiraIssue`

Se não houver transição correspondente, reportar (não abortar).

## Passo 11: Reportar

Resumo final:
- **PR:** `<URL>`
- **Reviewer:** `<reviewer>` (ou "nenhum" se não foi escolhido)
- **Jira:** `<ticket-id>` transicionado para `<transitions.review>` · comentário com link do PR adicionado

## Importante

- Nunca fazer force push nesta skill
- Nunca abrir PR rascunho (draft) a menos que o usuário peça explicitamente
- Não definir reviewer fixo: sempre perguntar ao usuário no Passo 6
