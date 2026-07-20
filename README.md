# ⚡ Steel Energy Predictor — Previsão de Consumo Energético Industrial

> Projeto Final — Módulo 1 | Desenvolvimento de IA para Análise Preditiva
> Curso: CarreiraTec IA — SCTEC / SENAI SC
> Autor: Raphael
> Versão do modelo: v1

---

## 📋 Sobre o Projeto

Este projeto desenvolve um pipeline completo de Machine Learning para
prever o consumo de energia elétrica (kWh) de uma planta siderúrgica
industrial, com base em variáveis operacionais e temporais.

**Problema preditivo:** Estimar o consumo energético em kWh da
DAEWOO Steel Co. (Coreia do Sul) a partir de parâmetros elétricos
e de turno operacional.

**Por que isso importa para o negócio:**
- Otimização de contratos de energia elétrica
- Redução de custos operacionais por excesso de demanda
- Planejamento antecipado da carga elétrica por turno
- Identificação de padrões anômalos de consumo

---

## 📊 Dataset

- **Fonte:** UCI Machine Learning Repository — Steel Industry Energy
  Consumption Dataset
- **Origem:** DAEWOO Steel Co. Ltd, Gwangyang, Coreia do Sul
- **Volume:** 35.040 registros × 11 colunas originais
- **Variável-alvo:** `Usage_kWh` (consumo de energia — valor contínuo)
- **Tipo de problema:** Regressão supervisionada

---

## 🔧 Tecnologias Utilizadas

- Python 3.x
- Pandas — manipulação e limpeza de dados
- NumPy — operações numéricas
- Scikit-learn — modelagem, escalonamento e validação
- Statsmodels — análise de multicolinearidade (VIF)
- Matplotlib / Seaborn — visualização de dados
- Joblib — serialização do modelo
- Jupyter Notebook — ambiente de desenvolvimento

---

## 🗂️ Estrutura do Projeto

```
steel-energy-prediction/
├── data/
│   ├── raw/
│   │   └── Steel_industry_data.csv          # Dataset original
│   ├── processed/
│   │   ├── steel_energy_eda.csv             # Checkpoint pós Fase 1
│   │   ├── steel_energy_cleaned.csv         # Checkpoint pós Fase 2 (limpo)
│   │   └── steel_energy_features.csv        # Checkpoint pós Fase 3 (features)
│   └── final/
│       ├── steel_energy_features.csv        # Base usada na Fase 4
│       ├── X_train.csv / X_test.csv         # Features escalonadas (treino/teste)
│       └── y_train.csv / y_test.csv         # Alvo (treino/teste)
├── notebooks/
│   └── pipeline_steel_energy.ipynb          # Notebook único com as 6 fases
├── outputs/
│   └── figures/                             # Gráficos gerados pelo pipeline (01–07)
├── models/
│   └── v1/
│       ├── modelo_regressao_v1.pkl          # Modelo campeão (KNN) versionado
│       ├── scaler_v1.pkl                    # StandardScaler de produção
│       └── metricas_v1.json                 # Metadados e métricas da versão
├── requirements.txt
└── README.md
```

---

## ⚙️ Como Executar

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd steel-energy-prediction
```

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

3. Baixe o dataset original em:
https://www.kaggle.com/datasets/csafrit2/steel-industry-energy-consumption
e coloque o CSV em `data/raw/`

4. Execute o notebook:
```bash
jupyter notebook notebooks/pipeline_steel_energy.ipynb
```

Execute todas as células em ordem — o pipeline é reprodutível
de ponta a ponta com `random_state=42`.

---

## 🔬 Pipeline — 6 Fases

**Fase 1 — EDA:** Análise exploratória com estatísticas descritivas,
histograma da variável-alvo (skewness ≈ 1,20), dispersão e heatmap
de correlação. Identificado data leakage em CO2 (r≈0,99).

**Fase 2 — Data Prep:** Remoção do data leakage (CO2), verificação
de duplicatas e ausentes (ambos zerados), contenção de outliers
por capping (percentis 1%/99%) nas variáveis com >1% de anomalias.

**Fase 3 — Feature Engineering:** Criação de `potencia_reativa_total`
(soma das componentes lagging + leading) e `periodo_dia` (faixas
de turno a partir de segundos desde meia-noite).

**Fase 4 — Preparação para Modelagem:** One-Hot Encoding nas
categóricas, análise VIF iterativa com 3 remoções justificadas
(VIF máximo final ≈ 3,24), split 80/20 e StandardScaler com
fit exclusivo no treino.

**Fase 5 — Modelagem:** Regressão Linear (R²≈0,910, RMSE≈10,11)
e KNN Regressor k=5 (R²≈0,981, RMSE≈4,63). Validação cruzada
5-fold na Regressão Linear (RMSE médio ≈9,89, desvio ≈0,08).

**Fase 6 — Avaliação e Versionamento:** Gráficos de reais vs
previstos e distribuição de resíduos (média ≈0,19 kWh, sem viés
sistemático). Modelo campeão retreinado na base completa e
versionado em models/v1/.

---

## 🏆 Resultados — Modelo Campeão

| Métrica | Regressão Linear | KNN (k=5) |
|---------|-----------------|-----------|
| MAE | — | ≈ 2,00 kWh |
| RMSE | ≈ 10,11 kWh | ≈ 4,63 kWh |
| R² | ≈ 0,910 | ≈ 0,981 |

**Modelo selecionado: KNeighborsRegressor (k=5)**
Critério: menor RMSE no conjunto de teste.

**Veredito de negócio:** Com MAE ≈ 2,00 kWh e R² = 0,981, o modelo
prevê o consumo energético com alta precisão. Em contratos industriais
de energia, essa margem de erro é operacionalmente aceitável para
planejamento de demanda e otimização de custos.

---

## 🔮 Melhorias Futuras

- **v2:** Testar Random Forest e Gradient Boosting para comparação
- **v3:** Incorporar dados de temperatura ambiente e calendário
  de feriados como variáveis externas
- **v4:** Desenvolver API REST com FastAPI para servir o modelo
  em produção
- **v5:** Implementar monitoramento de data drift para detectar
  degradação do modelo ao longo do tempo

---

## 📁 Modelo Versionado

- Arquivo: `models/v1/modelo_regressao_v1.pkl`
- Scaler: `models/v1/scaler_v1.pkl`
- Métricas: `models/v1/metricas_v1.json`

---

## 📜 Fonte dos Dados

Sathishkumar V E, Changsun Shin, Yongyun Cho. "Efficient energy
consumption prediction model for a data analytic-enabled industry
building in a smart city." Building Research & Information, 2021.
UCI Machine Learning Repository, ID 851.
