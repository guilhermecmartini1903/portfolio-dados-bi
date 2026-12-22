# Detecção de Fraude em Cartão de Crédito (Python, Scikit-Learn, XGBoost e SHAP)

Projeto do desafio **Detecção de Anomalias em Transações em Python** (DIO / Santander), integrado ao repositório `portfolio-dados-bi`.

## 1. Problema e por que a acurácia engana
O dataset tem forte desbalanceamento (~99,83% transações normais e ~0,17% fraudes). Um modelo que prevê sempre "não fraude" alcança acurácia altíssima, mas falha na detecção real de fraudes. Por isso, o foco da avaliação está na classe `1` (**recall**, **precisão**, **F1-score** e curvas ROC / Precision-Recall).

## 2. Dados e preparação
- **Fonte:** carregada em tempo de execução via URL pública (`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`), sem versionar o CSV no repositório.
- **Transformações:** `Amount_log` com `np.log1p`, padronização via `StandardScaler` (`Amount`, `Amount_log`, `Time`) dentro de `ColumnTransformer` / `Pipeline` (mantendo `V1`–`V28` sem vazamento de dados) e divisão estratificada (`80/20`, `random_state=42`).

## 3. Comparação de modelos (limiar 0.5)
| Modelo | Recall (Fraude) | Precisão (Fraude) | F1-Score | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | [preencher] | [preencher] | [preencher] | [preencher] | [preencher] |
| Random Forest | [preencher] | [preencher] | [preencher] | [preencher] | [preencher] |
| XGBoost | [preencher] | [preencher] | [preencher] | [preencher] | [preencher] |

![Curvas ROC e Precision-Recall](reports/figuras/curvas_roc_pr.png)

## 4. Ajuste de limiar (`0.5` vs `0.3`) e GridSearchCV
- **Regressão Logística (`GridSearchCV`):** melhor `C` e recall em validação cruzada conforme saída do notebook.
- **Trade-off no XGBoost:** reduzir o limiar de `0.5` para `0.3` aumenta o recall (captura mais fraudes), mas reduz a precisão (mais alertas para revisão).

## 5. Explicabilidade com SHAP
![SHAP Summary Plot](reports/figuras/shap_summary_xgboost.png)
![SHAP Feature Importance](reports/figuras/shap_bar_xgboost.png)

## 6. Adaptações em relação à aula
- Uso de `Pipeline` e `ColumnTransformer` para evitar *data leakage*.
- Ajuste de validação cruzada (`StratifiedKFold`) e `tree_method="hist"` para execução viável no Google Colab.

## 7. Estrutura
- `notebooks/01_fraude_cartao_recall_shap.ipynb`
- `reports/figuras/curvas_roc_pr.png`
- `reports/figuras/shap_summary_xgboost.png`
- `reports/figuras/shap_bar_xgboost.png`
- `requirements.txt`
