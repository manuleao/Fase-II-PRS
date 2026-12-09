# Projeto em BI e Analytics — Fase 2 (PUCRS)

Projeto acadêmico com dados públicos da Olist, referentes ao período de 2016 a 2018.

**Fonte dos dados:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

## Objetivo

Acompanhar a pontualidade das entregas e as avaliações dos clientes, além de estimar o risco de atraso com regressão logística.

## Como executar

Na raiz do repositório, rode:

```bash
pip install -r requirements.txt
python -m src.pipeline --data-dir data --output-dir results --no-download
```

O comando usa os quatro arquivos `.csv.gz` disponíveis em `data/` e grava os resultados em `results/`.

## Arquitetura

Os dados de pedidos, clientes, itens e avaliações são limpos, integrados e validados em Python com pandas. A base tratada mantém uma linha por pedido e alimenta os indicadores, os dashboards em Plotly e o modelo de regressão logística em scikit-learn.

## Resultados e documentação

- **Indicadores e auditoria:** `results/kpis.json` e `results/qualidade_dados.json`.
- **Avaliação do modelo:** `results/avaliacao_modelo.json`. O teste usa os 20% finais dos registros, ordenados pela data da compra. A comparação com o baseline é apresentada no relatório.
- **Dicionário de dados:** [dicionario_dados.md](dicionario_dados.md).

## Dashboards interativos

- [Desempenho logístico e avaliações](https://manuleao.github.io/Fase-II-PRS/01.html)
- [Qualidade dos dados e previsão de atraso](https://manuleao.github.io/Fase-II-PRS/02.html)
- [Explorador de indicadores por UF e mês](https://manuleao.github.io/Fase-II-PRS/03.html)

Os três dashboards publicados no GitHub Pages ficam na raiz do repositório. Ao executar o pipeline, os HTMLs são gerados em results/dashboards/. Os painéis precisam de conexão com a internet para carregar o Plotly.

## Limitações

O projeto é um estudo de caso hipotético com dados históricos de 2016 a 2018. Os resultados descrevem o período analisado.
