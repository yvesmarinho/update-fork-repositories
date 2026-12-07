<!-- Criado em: 07/12/2026 10:52 -->
<!-- Modificado em: 07/12/2026 10:52 -->
# Bug: segredo logado em texto claro (`scripts/mem_save.py`)

- **Origem**: alerta CodeQL `py/clear-text-logging-sensitive-data` (severidade alta).
- **Causa**: `get_security_report()` (`scripts/lib/sanitize.py`) montava o relatório com
  os primeiros 20 caracteres de cada segredo detectado (o valor inteiro, se menor), e
  `mem_save.py` logava esse relatório.
- **Correção**: o relatório passa a mostrar só o tipo e a quantidade de achados — nenhum
  trecho do valor detectado vai para o log.
- **Verificação**: relatório gerado para texto com token GitHub e e-mail não contém
  nenhum dos dois valores.
