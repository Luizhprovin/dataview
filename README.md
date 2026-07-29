# DataView — Análise Exploratória de Vendas

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=FFFFFF">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=FFFFFF">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=FFFFFF">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge">
  <img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=FFFFFF">
</p>

Pipeline reproduzível em Python para gerar, limpar e analisar dados sintéticos de vendas de varejo. O projeto transforma uma base propositalmente imperfeita em métricas de negócio, segmentação de clientes e visualizações prontas para análise.

> **Resultado em uma frase:** o pipeline processou os dados de ponta a ponta e identificou R$ 1,31 milhão em receita, forte assimetria no valor das vendas e dezembro como o mês de maior faturamento.

## Principais resultados

- **Receita total:** R$ 1.312.726,49.
- **Média por venda:** R$ 7.252,63; **mediana:** R$ 4.503,40, indicando concentração de vendas menores e influência de tickets altos.
- **Maior receita mensal:** dezembro, com R$ 182.903,03.
- **Menor receita mensal:** abril, com R$ 25.467,79.
- **Concentração das cinco maiores vendas:** 10,46% da receita.
- **Segmentação:** 28 clientes Ouro, 3 Prata e 3 Bronze, segundo as regras definidas no projeto.

> Os dados são sintéticos. Os resultados demonstram o processo analítico e não representam uma empresa real.

## Visualizações

### Receita ao longo do ano

![Receita total por mês](outputs/graficos/receita_por_mes.png)

### Produtos com maior receita

![Top 5 produtos por receita](outputs/graficos/top_produtos.png)

### Segmentação dos clientes

![Clientes por segmento](outputs/graficos/clientes_por_segmento.png)

Os demais gráficos, incluindo distribuição regional e pairplot, estão em [`outputs/graficos`](outputs/graficos).

## Perguntas de negócio

O projeto foi estruturado para responder:

- Como a receita se comporta ao longo dos meses e trimestres?
- Quais produtos, categorias e regiões apresentam melhor desempenho?
- Como a distribuição muda depois do tratamento de valores extremos?
- Quais clientes concentram maior valor e como podem ser segmentados?

## Pipeline

1. Geração determinística de 220 registros sintéticos, com `seed=42`.
2. Inclusão controlada de datas inválidas, valores ausentes, espaços e outliers.
3. Limpeza de strings, conversão de datas e remoção de registros inválidos.
4. Detecção e tratamento de outliers pelo intervalo interquartil (IQR).
5. Engenharia de atributos de receita, mês, trimestre, ano e faixa de valor.
6. Agregações por período, produto, categoria e região.
7. Segmentação de clientes em Bronze, Prata e Ouro.
8. Exportação de resultados em CSV, JSON, PNG e log de execução.

## Tecnologias

- Python 3
- pandas e NumPy
- Matplotlib e Seaborn
- Jupyter Notebook
- logging e pathlib da biblioteca padrão

## Como executar

```bash
git clone https://github.com/Luizhprovin/dataview.git
cd dataview

python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt

python3 notebooks/dataview.py
```

No Windows PowerShell, ative o ambiente com:

```powershell
.venv\Scripts\Activate.ps1
```

Também é possível abrir [`notebooks/dataview.ipynb`](notebooks/dataview.ipynb) no VS Code ou Jupyter e executar as células em ordem.

## Estrutura

```text
dataview/
├── data/
│   ├── raw/                 # base sintética original
│   ├── processed/           # versões após limpeza e tratamento
│   └── final/               # dataset enriquecido
├── notebooks/
│   ├── dataview.ipynb       # exploração executável
│   └── dataview.py          # pipeline em células Python
├── outputs/
│   ├── graficos/            # visualizações exportadas
│   ├── metricas_por_mes.csv
│   ├── segmentacao_clientes.csv
│   └── estatisticas_gerais.json
├── scripts/
├── README.md
└── requirements.txt
```

## Decisões e limitações

- A base sintética torna a execução reproduzível e evita dependência de uma fonte externa, mas limita conclusões sobre um negócio real.
- O método IQR foi adotado como regra simples e auditável; em dados reais, a remoção de extremos exigiria validação com especialistas do negócio.
- As faixas Bronze, Prata e Ouro são regras demonstrativas e não foram otimizadas por valor econômico.
- O projeto descreve associações; não procura estabelecer causalidade ou previsão.

## Artefatos

- [`data/final/vendas_final.csv`](data/final/vendas_final.csv): base final enriquecida.
- [`outputs/metricas_por_mes.csv`](outputs/metricas_por_mes.csv): desempenho mensal.
- [`outputs/segmentacao_clientes.csv`](outputs/segmentacao_clientes.csv): valor por cliente.
- [`outputs/estatisticas_gerais.json`](outputs/estatisticas_gerais.json): indicadores consolidados.
- [`outputs/pipeline.log`](outputs/pipeline.log): registro das etapas executadas.

## Demonstração

[Assistir ao vídeo do projeto no Google Drive](https://drive.google.com/file/d/1Cbc98pl5Khbn9YBHrpvMRS4Zvq_bz6-L/view?usp=sharing)

## Próximos passos

- Adicionar testes automatizados para limpeza, outliers e agregações.
- Publicar um dashboard interativo para exploração dos resultados.
- Adotar um dataset real e documentar sua procedência.
- Automatizar lint e testes com GitHub Actions.

---

Desenvolvido por [Luiz Henrique Provin](https://github.com/Luizhprovin).
