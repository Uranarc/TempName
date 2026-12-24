# Projeto QP2 (`fund_NLP`) — Classificação Multi-label de Tipos de Pokémon

Projeto individual de **Fundamentos de Processamento de Linguagem Natural (`fund_NLP`)**, correspondente à componente **QP2** (*modelos pré-treinados da família BERT*), no contexto do repositório `zuilpirola/fund_NLP`.

## 1. Tarefa Definida

- **Problema:** Classificação multi-label de texto (*Multi-label Text Classification*).
- **Entrada:** Descrições da Pokédex em inglês (*flavor texts*), com o nome da espécie mascarado por `[POKEMON]`.
- **Saída:** 1 ou 2 tipos elementais por entrada (entre as **18 classes oficiais**: `normal`, `fire`, `water`, `electric`, `grass`, `ice`, `fighting`, `poison`, `ground`, `flying`, `psychic`, `bug`, `rock`, `ghost`, `dragon`, `dark`, `steel`, `fairy`).

## 2. Estrutura do Repositório

```text
.
├── README.md                                  # Visão geral do projeto e instruções
├── requirements.txt                           # Dependências Python
├── .gitignore                                 # Ficheiros ignorados pelo Git
├── data/
│   ├── raw/
│   │   ├── pokeapi_cache/                     # Cache local em JSON (/pokemon-species e /pokemon)
│   │   └── pokedex_raw.csv                    # Registos brutos recolhidos da PokéAPI v2
│   └── processed/
│       ├── pokedex_clean.csv                  # Texto limpo, mascarado ([POKEMON]) e sem duplicados por espécie
│       ├── train.csv                          # Split de treino (~70%, por species_id)
│       ├── val.csv                            # Split de validação (~15%, por species_id)
│       └── test.csv                           # Split de teste (~15%, por species_id)
├── notebooks/
│   ├── 01_data_acquisition_eda.ipynb          # Recolha, limpeza, mascaramento, EDA e GroupShuffleSplit
│   ├── 02_baseline_tfidf.ipynb                # Baseline: TF-IDF + OneVsRestClassifier
│   ├── 03_bert_finetuning.ipynb               # Fine-tuning da família BERT com BCEWithLogitsLoss
│   └── 04_evaluation_error_analysis.ipynb     # Comparação no teste, análise de erros e vieses
├── src/                                       # Módulos auxiliares reutilizáveis
├── models/                                    # Checkpoints e modelos treinados
├── figures/                                   # Gráficos para o relatório e apresentação
├── report/
│   └── relatorio_qp2.md                       # Estrutura das 9 secções obrigatórias do relatório
└── presentation/
    └── slides_outline.md                      # Roteiro da apresentação oral (15 min)
```

## 3. Fluxo Experimental

1. **Dados e Divisão (`notebooks/01_data_acquisition_eda.ipynb`):**
   - Recolha via PokéAPI v2 (`/pokemon-species` + `/pokemon` com `is_default=True`).
   - Limpeza Unicode `NFKC`, remoção de `\u00ad`, quebras de linha e mascaramento `[POKEMON]`.
   - Divisão em treino/validação/teste com `GroupShuffleSplit` agrupado por `species_id` (sem *data leakage*).
2. **Baseline (`notebooks/02_baseline_tfidf.ipynb`):**
   - `TF-IDF` + `OneVsRestClassifier` (`LogisticRegression` / `LinearSVC`) avaliada nos mesmos dados de teste.
3. **Modelo Pré-treinado (`notebooks/03_bert_finetuning.ipynb`):**
   - *Fine-tuning* de um modelo da família BERT (ex.: `distilbert-base-uncased` ou `bert-base-uncased`) com saída multi-label e `BCEWithLogitsLoss`.
4. **Avaliação e Relatório (`notebooks/04_evaluation_error_analysis.ipynb`, `report/`, `presentation/`):**
   - Comparação com métricas multi-label adequadas (*Micro-F1*, *Macro-F1*, *PR-AUC*, *ROC-AUC*, *Hamming Loss*, *Exact Match*), análise de erros/vieses, relatório técnico e apresentação oral de 15 minutos.

## 4. Critérios de Avaliação (QP2)

- **50%** Apresentação oral individual (15 minutos + perguntas)
- **30%** Relatório técnico (9 secções obrigatórias)
- **20%** Relevância do problema, da tarefa e das escolhas do projeto
