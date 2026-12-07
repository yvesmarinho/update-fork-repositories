<!-- Criado em: 07/12/2026 12:37 -->
<!-- Modificado em: 07/12/2026 12:37 -->
# Bug: workflows herdados do scaffold falhando no CI

- **Origem**: revisão das notificações de falha de CI em 07/12/2026. Os defeitos
  vieram do template do `scaffold-project` (corrigido lá no PR do mesmo dia) e
  já falhavam na branch padrão, não só em PRs.

| Arquivo | Sintoma | Causa | Correção |
|---|---|---|---|
| `security-scan.yml` | `CodeQL Analysis (javascript)` abortava no `database finalize` (exit 32) | repositório sem código JavaScript | matriz só com `python` |
| `security-scan.yml` | `Secret Scanning`: "BASE and HEAD commits are the same" | `base` = branch padrão também em push/schedule | `base` só em `pull_request`; vazia nos demais eventos (scan do histórico inteiro) |
| `dependabot.yml` | atualização npm: "/package.json not found" | ecossistema sem manifesto | bloco `npm` removido |

- **Verificação**: YAML validado; `actionlint` sem erros; o CI deste PR roda os workflows alterados.
