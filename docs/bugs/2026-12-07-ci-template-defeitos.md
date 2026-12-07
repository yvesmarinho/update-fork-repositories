<!-- Criado em: 07/12/2026 12:37 -->
<!-- Modificado em: 07/12/2026 12:41 -->
# Bug: workflows herdados do scaffold falhando no CI

- **Origem**: revisão das notificações de falha de CI em 07/12/2026. Os defeitos
  vieram do template do `scaffold-project` (corrigido lá no PR do mesmo dia) e
  já falhavam na branch padrão, não só em PRs.

| Arquivo | Sintoma | Causa | Correção |
|---|---|---|---|
| `security-scan.yml` | `CodeQL Analysis (javascript)` abortava no `database finalize` (exit 32) | repositório sem código JavaScript | matriz só com `python` |
| `security-scan.yml` | `Secret Scanning`: "BASE and HEAD commits are the same" | `base` = branch padrão também em push/schedule | `base` só em `pull_request`; vazia nos demais eventos (scan do histórico inteiro) |
| `dependabot.yml` | atualização npm: "/package.json not found" | ecossistema sem manifesto | bloco `npm` removido |
| `git-validation.yml` | `Validate Branch Name` falhava no `setup-python` ("No file matched to requirements.txt or pyproject.toml") | `cache: "pip"` exige manifesto Python | `cache` removido (o job só usa a biblioteca padrão) |
| `git-validation.yml` | `Validation Summary` falhava em todo `push` com os demais jobs verdes | em `push` o job de título do PR é pulado e o resumo exigia `success` | resumo aceita `skipped` para o título |

- **Verificação**: YAML validado; `actionlint` sem erros no `security-scan.yml`. No `git-validation.yml` o `actionlint` só aponta avisos que já existiam, em linhas não alteradas por este PR (ver descrição do PR).
