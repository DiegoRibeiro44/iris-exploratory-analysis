# Iris Exploratory Analysis

Análise exploratória do dataset **Iris** com estatísticas descritivas, transformações simples e visualizações em 2D e 3D.

## Problema resolvido

Entender a distribuição dos atributos e a separação entre as espécies do conjunto Iris.

## Abordagem

- leitura do dataset local;
- estatística descritiva por coluna e por espécie;
- visualizações com histogramas, dispersão e matriz de dispersão.

## Stack

- Python 3.10+
- pandas, matplotlib

## Estrutura

```text
iris-exploratory-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── iris_data.csv      # base incluída (versionada)
├── outputs/
└── src/
    └── iris_exploratory_analysis.py
```

## Dados

A base (`data/raw/iris_data.csv`) acompanha o projeto e é versionada — não é preciso baixar nada. O caminho é resolvido de forma relativa via `Path(__file__)`.

## Como executar

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
python src/iris_exploratory_analysis.py
```

## Resultado esperado

O script imprime as dimensões do dataset, a contagem por espécie e estatísticas agregadas, e exibe (via `plt.show()`) os gráficos exploratórios.

## Licença

Código sob a [licença MIT](LICENSE). Dados, enunciados e outros materiais de terceiros seguem os termos de origem.
