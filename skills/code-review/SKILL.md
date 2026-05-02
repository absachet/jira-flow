---
description: Wrapper que delega a revisão de código para o skill `/optimus:code-review` do plugin optimus-claude no modo `deep` (loop iterativo de review-fix). Use antes de abrir PR para validar mudanças locais ou um branch diff.
disable-model-invocation: true
---

# Code Review Deep (wrapper para optimus)

Esta skill é um wrapper fino para `/optimus:code-review deep`. A revisão real é feita pela skill do plugin optimus-claude em modo deep — esta apenas localiza e segue as instruções dele, **sempre** ativando o modo `deep` (loop iterativo de review-fix até zero findings ou 5 iterações).

## Passo 1: Verificar que optimus está instalado

Procure pela skill em uma das seguintes localizações (em ordem):

1. `~/.claude/plugins/marketplaces/optimus-claude/skills/code-review/SKILL.md`
2. `$HOME/.claude/plugins/marketplaces/optimus-claude/skills/code-review/SKILL.md` (Linux/Mac)
3. `C:\Users\<user>\.claude\plugins\marketplaces\optimus-claude\skills\code-review\SKILL.md` (Windows)

Use `Glob` com pattern `**/optimus-claude/skills/code-review/SKILL.md` em `~/.claude/plugins/` se a localização padrão não funcionar.

Se não encontrar, informar ao usuário:
> O plugin `optimus-claude` não está instalado. Instale com `/plugin marketplace add https://github.com/oprogramadorreal/optimus-claude.git` e depois `/plugin install optimus@optimus-claude`.

E parar.

## Passo 2: Ler e seguir o SKILL.md do optimus em modo deep

Use `Read` no caminho encontrado e siga **exatamente** as instruções daquele arquivo, do começo ao fim, **sempre tratando a invocação como se tivesse sido `/optimus:code-review deep`**. Isso significa:

- No Passo 3 do optimus (Deep Mode Activation), considerar que o usuário invocou com `deep` e ativar o modo deep.
- Ainda exibir o aviso de deep mode e a confirmação via `AskUserQuestion` conforme o optimus instrui — o wrapper não pula a confirmação do usuário.
- Se o usuário escolher "Normal mode" na confirmação, prosseguir em modo normal (respeitando a escolha dele).
- Se não houver test command configurado em `.claude/CLAUDE.md`, o optimus fará fallback automático para modo normal com aviso — comportamento esperado.

Os caminhos `$CLAUDE_PLUGIN_ROOT` referenciados internamente pelo optimus resolvem para a raiz do plugin optimus-claude (não desta skill) — eles funcionam corretamente porque os arquivos referenciados existem dentro do próprio optimus.

Repasse quaisquer argumentos adicionais que o usuário tenha passado para `/jira-flow:code-review` (ex: `#123`, path filter, `"focus on src/auth"`) **junto** do `deep` (ex: `deep "review PR #42"`, `deep "focus on src/auth"`).

## Passo 3: Concluir

Após o optimus terminar, sugerir o próximo passo:
- Se issues foram encontradas e corrigidas (deep mode aplica fixes automaticamente) → `/jira-flow:commit` para commitar as correções acumuladas
- Se nenhum issue ou usuário pulou → `/jira-flow:pr` para abrir o pull request

## Importante

- Esta skill **não** duplica a lógica do optimus — sempre delega
- Esta skill **sempre** roda em modo `deep` por padrão (loop iterativo até zero findings ou 5 passes)
- O modo deep aplica fixes automaticamente sem aprovação por mudança — todas as alterações ficam como modificações locais para o usuário revisar com `git diff` antes de commitar
- Se quiser customizar o review específico para ADA, considere editar diretamente os agents do optimus ou criar uma skill independente em vez de modificar este wrapper
