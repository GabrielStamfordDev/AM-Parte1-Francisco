# Aprendizagem de Máquina (AM) — Parte 1

Repositório com os materiais, atividades e projeto referentes à **primeira parte** da disciplina de **Aprendizagem de Máquina (AM)** — período **2026.2**, ministrada pelo **Prof. Francisco**.

> **Nota:** A disciplina foi dividida em dois módulos ministrados por professores diferentes. Este repositório contempla exclusivamente o conteúdo da **Parte 1**.

## Estrutura do Repositório

```text
.
├── Atividades/                  # Listas de exercícios e resoluções (01 a 07)
│   ├── 01_Regressao_Linear/
│   ├── 02_Regressao_Logistica/
│   ├── 03_Perceptron/
│   ├── 04_Arvore_Decisao/
│   ├── 05_Bayesian/
│   ├── 06_K-means/
│   └── 07_Regras_Associacao/
├── Projeto/                     # Projeto prático da Parte 1 (Spambase)
│   ├── Projeto-AMG-2026-2.pdf   # Enunciado do projeto
│   ├── Projeto_Notebook.ipynb   # Notebook com experimentos e análises
│   ├── Projeto_Python.py        # Script Python exportado do notebook
│   ├── Relatorio.pdf            # Relatório final
│   ├── Slides.pdf               # Apresentação do projeto
│   ├── spambase.data            # Base de dados (UCI Spambase)
│   └── spambase.names           # Descrição dos atributos da base
├── Slides/                      # Slides das aulas (01 a 23)
└── Links.txt                    # Links de videoaulas e materiais complementares
```

## Conteúdo Abordado

### Atividades (`Atividades/`)
1. **Regressão Linear** (`01_Regressao_Linear`)
2. **Regressão Logística** (`02_Regressao_Logistica`)
3. **Perceptron** (`03_Perceptron`)
4. **Árvore de Decisão** (`04_Arvore_Decisao`)
5. **Aprendizagem Bayesiana / Naive Bayes** (`05_Bayesian`)
6. **Agrupamento Particional — K-means** (`06_K-means`)
7. **Regras de Associação** (`07_Regras_Associacao`)

### Projeto Prático (`Projeto/`)
Projeto de Aprendizado de Máquina com o Spambase do UCI Machine Learning Repository
Link Dataset: https://archive.ics.uci.edu/dataset/94/spambase
Experimentos de aprendizagem não supervisionada e supervisionada:
- **Pré-processamento e Normalização:** comparação entre `StandardScaler`, `MinMaxScaler`, `RobustScaler` e dados sem normalização, além de análise com **PCA**.
- **Agrupamento:** aplicação do algoritmo **K-means** com seleção de $k$ baseada no **Coeficiente de Silhueta**.
- **Classificação e Curvas de Aprendizagem:** avaliação de modelos com **KNN**, **Regressão Logística**, **Naive Bayes**, **Árvore de Decisão** e **Random Forest**.

### Materiais de Apoio (`Slides/` e `Links.txt`)
- 23 conjuntos de slides cobrindo introdução a AM, regressão linear e logística, redes neurais (Perceptron/Adaline), árvores de decisão, bagging, aprendizagem bayesiana, validação e seleção de modelos, clustering particional e hierárquico, modelos de mistura (EM), SOM, Kernel K-means e regras de associação.
- Curadoria de videoaulas complementares em `Links.txt`.

## Tecnologias Utilizadas (Projeto)

- **Python 3**
- **Jupyter Notebook / Google Colab**
- **Pandas** e **NumPy**
- **Matplotlib**
- **Scikit-learn**
