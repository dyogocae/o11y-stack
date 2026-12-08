# o11y-stack

Repositório de referência para o lab da aula de Observabilidade.

| Arquivo | Para que serve |
|---|---|
| `aula-2/k6/carga.js` | Teste de carga do k6, com os cenários `normal`, `latencia`, `erros` e `saturacao` |
| `aula-2/grafana/dashboards/golden-signals.json` | Dashboard dos 4 golden signals para o Grafana |

O passo a passo está em [gersoncarneiro.dev/obs-aulas](https://gersoncarneiro.dev/obs-aulas/).

Na raiz do repositório, execute `docker compose up --build -d` para iniciar a stack.
O `compose.yaml` usa os arquivos de configuração e a aplicação em `aula-2/`.
