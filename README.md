# 📊 Case Study: Análise de Custos de Seguro de Saúde

## 📋 Descrição do Projeto

Este projeto apresenta uma análise completa dos custos de seguro de saúde, utilizando técnicas de análise exploratória de dados e modelagem preditiva. O objetivo é entender os fatores que influenciam os custos de seguro e desenvolver um modelo capaz de estimar esses custos com base em características individuais.

## 🎯 Objetivos

1. **Análise Descritiva**: Compreender a distribuição e características dos dados
2. **Análise Diagnóstica**: Identificar os principais fatores que influenciam os custos
3. **Modelagem Preditiva**: Construir um modelo de regressão linear para estimar custos de seguro

## 📁 Estrutura do Projeto

```
Custos de seguro/
├── data/
│   └── insurance.csv          # Dataset com informações de seguros
├── notebook/
│   └── custo_seguro.ipynb     # Notebook principal com análises
├── src/
│   └── Main.java              # Código fonte adicional
└── README.md                  # Este arquivo
```

## 📊 Dataset

O dataset contém **1.338 registros** com as seguintes variáveis:

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `age` | Numérica | Idade do beneficiário |
| `sex` | Categórica | Sexo (male/female) |
| `bmi` | Numérica | Índice de Massa Corporal |
| `children` | Numérica | Número de filhos/dependentes |
| `smoker` | Categórica | Status de fumante (yes/no) |
| `region` | Categórica | Região dos EUA (northeast, northwest, southeast, southwest) |
| `charges` | Numérica | **Custos de seguro (variável alvo)** |

## 🔍 Principais Descobertas

### Análise Exploratória

- **Distribuição de Idade**: Variação de 18 a 64 anos
- **IMC Médio**: Aproximadamente 30.66
- **Impacto do Tabagismo**: Fumantes apresentam custos significativamente maiores
- **Distribuição de Custos**: Assimétrica positiva, com transformação logarítmica aplicada

### Visualizações Incluídas

- Distribuição de idade, IMC e número de filhos
- Comparação de custos entre fumantes e não-fumantes
- Distribuição dos custos (original e transformada)
- Análise por região geográfica

## 🤖 Modelagem

### Modelo: Regressão Linear

**Pré-processamento:**
- Transformação logarítmica da variável alvo (`log1p`)
- Escalonamento robusto para variáveis numéricas (`RobustScaler`)
- One-Hot Encoding para variáveis categóricas
- Feature engineering: criação da variável `smoker_age` (interação)

**Divisão dos Dados:**
- Treinamento: 80% (1.070 registros)
- Teste: 20% (268 registros)

### 📈 Resultados do Modelo

| Métrica | Conjunto de Teste | Conjunto de Treino |
|---------|-------------------|-------------------|
| **MAE** | 3.159,21 | 3.598,87 |
| **MSE** | 31.829.647,92 | 39.463.376,07 |
| **R²** | **0.7950** | 0.7266 |

**Interpretação:**
- O modelo explica **79,5%** da variabilidade dos custos no conjunto de teste
- Erro médio absoluto de aproximadamente **$3.159** nas previsões
- Modelo apresenta boa generalização (sem overfitting significativo)

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação de dados
- **NumPy**: Operações numéricas
- **Matplotlib & Seaborn**: Visualizações
- **Scikit-learn**: Modelagem e métricas
  - `LinearRegression`
  - `RobustScaler`
  - `OneHotEncoder`
  - `Pipeline` e `ColumnTransformer`

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Executando o Notebook

1. Clone o repositório
2. Navegue até a pasta do projeto
3. Inicie o Jupyter Notebook:

```bash
jupyter notebook notebook/custo_seguro.ipynb
```

## 📝 Conclusões

1. **Fumantes** têm custos de seguro significativamente maiores
2. **Idade** e **IMC** são fatores importantes na determinação dos custos
3. O modelo de regressão linear apresenta **bom desempenho** (R² = 0.795)
4. A transformação logarítmica melhorou a modelagem dos dados

## 🔮 Próximos Passos

- [ ] Testar modelos mais complexos (Random Forest, XGBoost)
- [ ] Realizar análise de resíduos mais detalhada
- [ ] Implementar validação cruzada
- [ ] Criar dashboard interativo para visualizações
- [ ] Adicionar análise de importância de features

## 👤 Autor

Desenvolvido como parte de um estudo de caso sobre análise preditiva de custos de seguro de saúde.

## 📄 Licença

Este projeto é disponibilizado para fins educacionais.

---

**Data da Última Atualização**: Junho de 2026