# Relatório Técnico — Projeto QP2 (`fund_NLP`)

**Título sugerido:** Classificação Multi-label de Tipos de Pokémon a partir de Descrições da Pokédex com Modelos da Família BERT  
**Disciplina:** Fundamentos de Processamento de Linguagem Natural (`fund_NLP`)  
**Modalidade:** Trabalho Individual — QP2  

---

## 1. Abstract
> **O que incluir:** Resumo conciso (150–250 palavras) cobrindo: (i) definição da tarefa multi-label, (ii) origem e dimensão dos dados da PokéAPI v2, (iii) pré-processamento e split sem *leakage* por `species_id`, (iv) comparação entre a baseline (`TF-IDF` + `OneVsRestClassifier`) e o modelo BERT escolhido, e (v) principais resultados quantitativos obtidos no conjunto de teste.

---

## 2. Introduction
> **Requisito obrigatório:** Contextualização e motivação da tarefa com **pelo menos 5 artigos científicos relevantes** (incluindo trabalhos relacionados e investigação recente).

### Pontos a cobrir
- Relevância da classificação multi-label em textos curtos e descritivos (onde pistas semânticas implícitas coocorrem para múltiplos atributos).
- Desafios específicos de textos ficcionais/enciclopédicos curtos (Pokédex *flavor texts*): vocabulário figurativo, desequilíbrio de classes, risco de memorização lexical de entidades.
- Evolução de representações esparsas (`TF-IDF`) para modelos pré-treinados bidirecionais da família BERT.
- Síntese das contribuições deste trabalho individual.

### Sugestões de artigos base para citar (verificar e complementar)
1. **Devlin et al. (2019)** — *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* (NAACL-HLT 2019).
2. **Sanh et al. (2019)** — *DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter* (arXiv:1910.01108) *(ou Liu et al., 2019 para RoBERTa)*.
3. **Adhikari et al. (2019)** — *DocBERT: BERT for Document Classification* (arXiv:1904.08398) — aplicação de BERT a classificação multi-label.
4. **Chalkidis et al. (2019)** — *Large-Scale Multi-Label Text Classification on EU Legislation* (ACL 2019).
5. **Lu et al. (2023)** — *MuG: A Multimodal Classification Benchmark on Game Data with Tabular, Textual, and Visual Fields* (Findings of EMNLP 2023) — inclui tarefas de previsão de tipos de Pokémon.
6. **Hämäläinen et al. (2021)** — *How Cute is Pikachu? Gathering and Ranking Pokémon Properties from Data with Pokémon Word Embeddings* (arXiv:2108.09546).
7. **Nam et al. (2014)** — *Large-scale Multi-label Text Classification — Revisiting Neural Networks* (ECML-PKDD 2014) — formulação com entropia cruzada binária e limiarização.

---

## 3. Dataset
> **O que incluir:** Origem, estrutura, dimensão, rótulos, divisões e pré-processamento.

- **Origem e recolha:** PokéAPI v2 (`/pokemon-species` e `/pokemon` com variedade `is_default=True`), cache local em `data/raw/pokeapi_cache/`.
- **Dimensão e estrutura:** Número total de espécies (`1025`), entradas brutas em inglês (`16 802`), e entradas únicas após deduplicação por `(species_id, text)` (`9 129`).
- **Rótulos:** Vetor binário multi-label de 18 tipos elementais (1 ou 2 tipos por espécie; cardinalidade média ≈ `1.49`). Referir distribuição e desequilíbrio de classes (incluir gráfico de `figures/eda_distributions.png`).
- **Pré-processamento:** Normalização Unicode `NFKC`, remoção de *soft hyphens* (`\u00ad`) e caracteres de controlo (`\n`, `\r`, `\f`, `\t`), junção de palavras partidas por hífen, mascaramento lexical `[POKEMON]` para evitar memorização pelo nome da espécie.
- **Divisão dos dados:** `GroupShuffleSplit` agrupado por `species_id` (Treino: ~70% / Validação: ~15% / Teste: ~15%), garantindo zero sobreposição de espécies entre *splits*.

---

## 4. Task and Method
> **Requisito obrigatório:** Descrição da tarefa e do método apoiada por **pelo menos 3 referências relevantes**.

- **Formulação da tarefa:** Classificação multi-label $f: x \rightarrow \{0, 1\}^{18}$ com previsão esperada de 1 ou 2 tipos.
- **Modelo pré-treinado escolhido:** Justificação do modelo da família BERT selecionado (ex.: `distilbert-base-uncased` / `bert-base-uncased` / `roberta-base`), arquitetura, origem (Hugging Face) e *tokenizer* (WordPiece/BPE, tratamento de `[POKEMON]`, `max_length`).
- **Estratégia de fine-tuning:** Cabeça linear sobre a representação `[CLS]`/`<s>`, função de perda `BCEWithLogitsLoss`, otimizador `AdamW`, escalonamento linear com *warmup*, e calibração do limiar $\tau$ no conjunto de validação (e avaliação com/sem restrição 1–2 rótulos).

---

## 5. Experimental Setup
> **O que incluir:** Tudo o que é necessário para reproduzir a experiência.

- **Baseline:** `TF-IDF` + `OneVsRestClassifier` (`LogisticRegression` / `LinearSVC`), espaço de pesquisa de hiperparâmetros na validação.
- **Configuração do modelo BERT:** *Seed* (`42`), `batch_size`, `learning_rate`, `epochs`, `weight_decay`, `max_length`, seleção do melhor *checkpoint* na validação.
- **Métricas comparáveis:** Micro-F1, Macro-F1, Weighted-F1, Samples-F1, Exact Match, Hamming Loss, Micro/Macro ROC-AUC e PR-AUC.
- **Recursos computacionais:** Hardware (CPU/GPU, RAM) e tempo aproximado de treino.

---

## 6. Results
> **O que incluir:** Resultados da baseline e do modelo BERT nos **mesmos dados de teste**, com tabelas/figuras e explicação do significado de cada métrica.

- Tabela comparativa global (Baseline vs. BERT no conjunto de teste).
- Análise de desempenho por tipo elemental (F1 / PR-AUC por classe, destacando classes frequentes vs. minoritárias).
- Curvas de treino/validação e impacto da calibração de limiar.

---

## 7. Discussion
> **O que incluir:** Interpretação crítica, análise de exemplos de erro, limitações e possíveis vieses.

- Comparação qualitativa e quantitativa: onde o contexto semântico do BERT supera o `TF-IDF` (e onde ainda falha).
- Exemplos reais de falsos positivos e falsos negativos no conjunto de teste (ex.: descrições comportamentais sem pistas elementais diretas, Pokémon de duplo tipo em que o 2.º tipo é omitido na Pokédex).
- Vieses e limitações: desequilíbrio entre tipos (ex.: `water`/`normal` vs. `ice`/`ghost`), estilo repetitivo entre versões de jogos, resíduos ou ambiguidade de descrições antigas vs. recentes, restrições computacionais.

---

## 8. Conclusion
> **O que incluir:** Síntese dos principais achados e próximos passos possíveis (ex.: `pos_weight` ou *Focal Loss*, modelos maiores com GPU, *ensembles*, incorporação de metadados não textuais).

---

## 9. References
> **O que incluir:** Lista completa e padronizada (APA/ACL/IEEE) de todos os artigos científicos, do dataset/API (PokéAPI v2) e dos modelos/bibliotecas utilizados (Hugging Face Transformers, scikit-learn, PyTorch).
