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
O agente escolhe sozinho entre 8 ferramentas (veredito de preco, perfil, comparacao, resumos, estatisticas por modelo, `buscar_carros` por custo-beneficio e `carros_semelhantes`, recuperacao por similaridade). Com `GROQ_API_KEY` ele roda ao vivo; sem chave, o notebook mostra as gravacoes em `llm_cache/agente/`. Para conversar, defina `CONVERSAR = True` na ultima celula da secao 7.

## Ambiente testado
Python 3.12.13 (Jupyter local). Para reproduzir:

    conda create -n mineracao312 python=3.12 -y
    conda activate mineracao312
    pip install -r requirements.txt
    python -m ipykernel install --user --name mineracao312
    jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=mineracao312 projeto_final.ipynb

Com o llm_cache/ presente nao ha chamadas a API; sem ele, a primeira execucao leva alguns minutos por causa do limite de requisicoes do Groq.
