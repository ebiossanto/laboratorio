# Laboratório de Pesquisa e Desenvolvimento

Laboratório pessoal para experimentos, testes e validações/certificações.

## Como este lab é organizado

- **Código e documentos** ficam aqui (`Documents\Projeto Padrão`) — sincronizados/versados com Git.
- **Dados pesados** ficam em `D:\lab` (datasets, artefatos, caches, ferramentas portáteis).

## Estrutura do repositório

```
Projeto Padrão/
├── experimentos/    # cada experimento tem sua pasta
├── infra/           # scripts de ambiente, Docker, configs
├── notebooks/       # análises exploratórias
├── docs/            # planejamento, registros, certificações
├── scripts/         # utilitários e automações
└── tests/           # testes e validações
```

## Convencções

- Cada experimento vira uma pasta em `experimentos/` com:
  - `README.md` — objetivo, hipótese, resultado
  - `run.*` — como reproduzir
  - `metrics.*` — métricas/validação
- Experimentos bem-sucedidos viram certificações em `docs/certificacoes/`.
