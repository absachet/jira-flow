---
description: Cria commit local com mensagem convencional baseada nas alterações atuais e no ID do ticket Jira extraído do nome da branch (ex: feature/ada-616 → ADA-616). Não faz push.
disable-model-invocation: true
---

# Commit

Analisa as alterações locais, gera uma mensagem de commit convencional incluindo o ID do ticket, e faz commit localmente.

## Passo 0: Carregar configuração

Ler `.claude/jira-config.json` do working directory atual (mesmo arquivo usado pelas outras skills do `jira-flow`). Os campos relevantes para esta skill são:
- `<targetBranch>` — usada para identificar branch protegida
- `<issueTypes>` — mapa de Jira issue type → `{ branchPrefix, commitType }`. O `branchPrefix` aqui é usado **na direção inversa**: dado o prefixo da branch atual, encontrar o `commitType` correspondente.

Se o arquivo não existir, instruir o usuário a rodar `/jira-flow:next-task` primeiro (ele cria o config) ou criar manualmente — exibir um exemplo mínimo:
```json
{
  "targetBranch": "develop",
  "issueTypes": {
    "Story": { "branchPrefix": "feature", "commitType": "feat" },
    "Task":  { "branchPrefix": "task",    "commitType": "chore" },
    "Bug":   { "branchPrefix": "fix",     "commitType": "fix" }
  }
}
```
Daí abortar.

Se o arquivo existir mas estiver malformado, reportar e abortar.

Branches protegidas (não permitidas para commit direto): a união de `<targetBranch>` + `["main", "master"]`.

## Passo 1: Detectar branch e ticket

```bash
git rev-parse --abbrev-ref HEAD
```

Se a branch atual estiver em **branches protegidas** (Passo 0), **abortar** e instruir o usuário a criar uma feature branch antes (recomendar `/jira-flow:next-task`).

Tentar extrair `<prefix>` e `<ticket-id>` do padrão `<prefix>/<key>` onde `<key>` segue o formato `[a-z]+-[0-9]+` (a key Jira lowercase). Se a branch seguir esse padrão:
- Procurar o `<prefix>` em `<issueTypes>[*].branchPrefix` (case-insensitive). Quando encontrado, usar o `commitType` correspondente. Caso o prefixo não esteja em nenhuma entrada, **inferir** o conventional type pelos diffs (ver Passo 3) e avisar o usuário.
- `<ticket-id>` em uppercase: ex `ada-616` → `ADA-616`.

Se a branch não seguir esse padrão, perguntar via `AskUserQuestion`:
- Inferir tipo pelo conteúdo das mudanças e seguir sem ticket
- Cancelar

## Passo 2: Coletar mudanças

```bash
git status --short
git diff --cached --stat
git diff --cached
git diff --stat
git diff
```

Se não houver mudanças (staged, unstaged, ou untracked), parar e informar.

## Passo 3: Gerar mensagem de commit

Padrão da mensagem:

```
<conventional-type>(<TICKET-ID>): <descrição imperativa em pt-BR, minúscula, sem ponto final>

<corpo opcional — bullets descrevendo as mudanças, quando relevante>
```

Sem ticket (branch fora do padrão):
```
<conventional-type>: <descrição imperativa em pt-BR>
```

Diretrizes:
- Linha de assunto ≤ 72 caracteres
- Descrição em português, voz imperativa ("adiciona", "corrige", "atualiza")
- Corpo apenas se a mudança for não-trivial (3+ arquivos ou mudança que precise contexto). Bullets curtos (uma linha cada).
- **NÃO** adicionar `Co-Authored-By: Claude` ou similares — usuário não usa esse padrão neste projeto

Inferir o type observando os diffs:
- Novo arquivo de feature, novo endpoint, novo componente UI → `feat`
- Bug fix, correção de comportamento → `fix`
- Refactor sem mudança de comportamento → `refactor`
- Mudança apenas em testes → `test`
- Documentação → `docs`
- Estilo, formatação → `style`
- Configuração, deps, build → `chore`

Se o type inferido divergir do `commitType` mapeado pela branch, usar o inferido (a mudança real fala mais alto que o nome da branch) — mas mencionar a divergência ao usuário no Passo 5.

## Passo 4: Triagem de arquivos sensíveis

Se `git status --short` mostrar arquivos untracked (`??`):
- Listar para o usuário
- Avisar fortemente sobre arquivos suspeitos: `.env`, `*.key`, `*.pem`, `*.pfx`, `credentials.*`, `secrets.*`, `appsettings.Development.json`, `*.sqlite`, `*.db`, `local.settings.json`
- Use `AskUserQuestion` — header "Untracked", question "Incluir arquivos untracked?":
  - **Incluir todos**
  - **Excluir todos**
  - **Escolher individualmente** (perguntar arquivo a arquivo)

## Passo 5: Apresentar e confirmar

Mostrar:
- **Branch:** `<branch>`
- **Mensagem:**
  ```
  <mensagem completa, subject + body>
  ```
- **Arquivos a stagear:** lista

Use `AskUserQuestion` — header "Commit", question "Como prosseguir?":
- **Commitar** — fazer o commit local
- **Editar mensagem** — usuário fornece ajuste, voltar ao passo 5
- **Cancelar** — abortar sem mudanças

## Passo 6: Stage e commit

Stage com arquivos específicos (preferir a `git add -A`):
```bash
git add <arquivo1> <arquivo2> ...
```

Commit com heredoc para preservar multilinhas:
```bash
git commit -m "$(cat <<'EOF'
<mensagem>
EOF
)"
```

Se o commit falhar (hook pre-commit, etc.), reportar o erro e parar — não tentar `--amend` nem `--no-verify`. Pedir ao usuário para resolver.

## Passo 7: Reportar e próximo passo

```bash
git log -1 --oneline
```

Mostrar o hash curto + assunto do commit criado.

Sugerir próximo passo:
- Se há mais trabalho a fazer → continuar implementação
- Se a tarefa está pronta para revisão → `/jira-flow:code-review` antes do PR
- Se já passou pela revisão → `/jira-flow:pr`

## Importante

- **Nunca** fazer `git push` nesta skill
- **Nunca** usar `--no-verify` ou pular hooks
- **Nunca** usar `--amend` em commits já existentes
- Não commitar arquivos sensíveis mesmo se o usuário aceitar — avisar e excluir do staging
