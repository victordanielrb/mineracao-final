# Projeto final: carros usados (Mineração de Dados + LLM)

Notebook: `projeto_final.ipynb` (proposta: Entrega 1, DSM 6).

## Como rodar
1. `pip install -r requirements.txt`
2. Dados em `data/car_price_prediction.csv` (já incluído; espelho público do dataset do Kaggle `deepcontractor/car-price-prediction-challenge`).
3. Para a parte de LLM: copie `.env.example` para `.env` e coloque sua `GROQ_API_KEY` (modelo padrão `openai/gpt-oss-120b`, mude com `GROQ_MODEL`). Sem chave, o notebook roda inteiro, só sem os textos da LLM.
4. Abra o notebook e rode tudo (ou `jupyter nbconvert --to notebook --execute --inplace projeto_final.ipynb`).

## Saídas
`figs/` (gráficos), `resultado_base_analisada.csv`, `resultado_top_outliers.csv`, `llm_cache/` (respostas da LLM em cache).

A LLM só recebe resumos agregados; vereditos e números vêm do código.

No Google Colab, use a aba Secrets (segredo GROQ_API_KEY). O chat da secao 7 e um agente do Google ADK (google-adk + litellm), instalado automaticamente pelo notebook.
