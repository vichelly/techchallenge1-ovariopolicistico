# Tech Challenge - Fase 1 | Pos Tech IADT

## Deteccao de Sindrome dos Ovarios Policisticos (SOP/PCOS) com Machine Learning

Sistema de Machine Learning para suporte ao diagnostico de PCOS (Polycystic Ovary Syndrome), auxiliando profissionais de saude na identificacao precoce da condicao.

### Dataset

[Polycystic Ovary Syndrome (PCOS) - Kaggle](https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos)

- 541 pacientes, 42 features clinicas e laboratoriais
- Variavel alvo: `PCOS (Y/N)` - classificacao binaria
- Features incluem: dados antropometricos, hormonais, ultrassonograficos e sintomas clinicos

### Estrutura do Projeto

```
techchallenge/
├── data/
│   ├── PCOS_data_without_infertility.xlsx   # Dataset principal
│   └── PCOS_infertility.csv                 # Dataset complementar
├── notebooks/
│   ├── pcos_classification.ipynb            # Notebook principal (codigo fonte)
│   ├── pcos_classification_executed.ipynb   # Notebook com outputs
│   └── fig_*.png                            # Graficos gerados
├── requirements.txt
└── README.md
```

### Requisitos

- Python 3.10+
- Dependencias listadas em `requirements.txt`

### Como Executar

```bash
# Criar ambiente virtual
python3 -m venv .venv
source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# No macOS, instalar libomp para XGBoost
brew install libomp

# Executar o notebook
jupyter notebook notebooks/pcos_classification.ipynb
```

### Pipeline do Projeto

1. **Exploracao de Dados (EDA)**
   - Estatisticas descritivas e visualizacoes
   - Distribuicao da variavel alvo (67.3% sem PCOS, 32.7% com PCOS)
   - Analise de sintomas por grupo (hiperandrogenismo, irregularidade menstrual)
   - Boxplots comparativos das features clinicas

2. **Pre-processamento**
   - Limpeza de colunas e conversao de tipos (AMH, beta-HCG de texto para numerico)
   - Tratamento de valores ausentes (mediana)
   - Normalizacao com StandardScaler
   - Analise de correlacao (Pearson) com heatmap

3. **Modelagem** - 5 algoritmos de classificacao:
   - Regressao Logistica (baseline linear)
   - KNN (K-Nearest Neighbors)
   - Arvore de Decisao
   - Random Forest
   - XGBoost

4. **Avaliacao**
   - Validacao cruzada estratificada (5-fold)
   - Metricas: Accuracy, Precision, Recall, F1-Score, AUC-ROC
   - Matrizes de confusao e curvas ROC
   - Explicabilidade: Feature Importance (Random Forest) e SHAP (XGBoost)

### Resultados

| Modelo               | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|----------------------|----------|-----------|--------|----------|---------|
| **XGBoost**          | **0.936**| **0.968** | 0.833  | **0.896**| **0.954**|
| Random Forest        | 0.927    | 0.939     | 0.861  | 0.899    | 0.949   |
| Regressao Logistica  | 0.899    | 0.857     | 0.833  | 0.845    | 0.944   |
| KNN                  | 0.872    | 0.857     | 0.750  | 0.800    | 0.905   |
| Arvore de Decisao    | 0.835    | 0.821     | 0.639  | 0.719    | 0.827   |

**Melhor modelo**: XGBoost com F1-Score de 0.896 e AUC-ROC de 0.954.

### Features Mais Importantes (SHAP)

1. Numero de foliculos (L e R)
2. Crescimento de pelos (hair growth)
3. Ganho de peso
4. AMH (hormonio anti-Mulleriano)
5. Escurecimento da pele
6. Ciclo menstrual (regular/irregular)
7. Endometrio
8. BMI

### Discussao Critica

- O modelo atinge performance alta (AUC > 0.95), consistente com a relevancia clinica das features
- **Recall de 83.3%**: em um cenario de triagem, cerca de 1 em 6 pacientes com PCOS nao seria detectada — o threshold pode ser ajustado para aumentar sensibilidade
- O SHAP permite explicar cada predicao individual, aumentando a confianca do medico
- **Limitacoes**: dataset de uma unica instituicao (541 pacientes), necessidade de validacao externa
- **O medico sempre deve ter a palavra final**: o sistema serve como ferramenta de apoio, nao de substituicao

### Autores

Grupo do Tech Challenge - Pos Tech IADT
