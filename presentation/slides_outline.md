# Roteiro da Apresentação Oral Individual (15 minutos + perguntas) — QP2 (`fund_NLP`)

**Critérios avaliados (50% da nota):** Clareza, organização, compreensão do trabalho, interpretação dos resultados e resposta às perguntas.

---

## Estrutura Sugerida (~10–12 slides | 15 minutos)

1. **Slide 1 — Título e Enquadramento (1 min)**
   - Título do trabalho, nome do aluno, UC `fund_NLP` (QP2).
   - Objetivo em uma frase: prever 1 ou 2 tipos de Pokémon a partir de descrições da Pokédex usando modelos da família BERT.

2. **Slide 2 — Motivação e Relevância da Tarefa (1.5 min)**
   - Porquê classificação multi-label em texto curto e descritivo.
   - Desafios linguísticos: linguagem metafórica, ausência de menção explícita do tipo, associação entre comportamento/ecologia e tipos elementais.

3. **Slide 3 — Dados e Pré-processamento (2 min)**
   - Recolha via PokéAPI v2 (`/pokemon-species` + `/pokemon` `is_default=True`).
   - Dimensão: 1025 espécies, 16 802 entradas brutas → 9 129 únicas.
   - Limpeza (`NFKC`, `\u00ad`, quebras de linha) e mascaramento `[POKEMON]` para evitar *shortcut learning* pelo nome.
   - Gráfico de distribuição das 18 classes e cardinalidade (1 vs. 2 tipos).

4. **Slide 4 — Divisão Sem Data Leakage (1 min)**
   - Por que o split aleatório simples falha (mesma espécie repetida entre versões).
   - `GroupShuffleSplit` por `species_id` (70% / 15% / 15%) e garantia de 0 sobreposição.

5. **Slide 5 — Baseline Obrigatória (`TF-IDF` + `OneVsRestClassifier`) (1.5 min)**
   - Representação lexical (unigramas/bigramas) + classificação binária independente por tipo.
   - Escolha de hiperparâmetros na validação e limiarização.

6. **Slide 6 — Modelo Pré-treinado da Família BERT (2 min)**
   - Modelo escolhido, tokenizer, `[CLS]` + camada linear com 18 saídas.
   - Função de perda `BCEWithLogitsLoss`, hiperparâmetros e estratégia de *fine-tuning*.

7. **Slide 7 — Setup Experimental e Métricas Multi-label (1.5 min)**
   - Avaliação nos **mesmos dados de teste**.
   - Significado de Micro-F1, Macro-F1, PR-AUC, Exact Match e Hamming Loss.

8. **Slide 8 — Resultados Comparativos (2 min)**
   - Tabela Baseline vs. BERT no teste.
   - Desempenho por classe (tipos fáceis vs. difíceis).

9. **Slide 9 — Análise de Erros e Vieses (1.5 min)**
   - 2–3 exemplos concretos do conjunto de teste (acertos interessantes e falhas típicas).
   - Vieses dos dados (desequilíbrio de tipos, tipos secundários omitidos na descrição).

10. **Slide 10 — Limitações, Conclusões e Próximos Passos (1 min)**
    - Síntese do ganho do BERT face à baseline e trabalhos futuros.

---

## Perguntas Frequentes para Preparar (Q&A)
- Por que razão utilizou `BCEWithLogitsLoss` em vez de `CrossEntropyLoss`?
- Como garantiu que não existe *data leakage* entre treino e teste?
- Por que motivo mascarar o nome do Pokémon com `[POKEMON]`?
- Qual a diferença entre *Micro-F1* e *Macro-F1* neste dataset desequilibrado?
- Como foi escolhido o limiar (*threshold*) de decisão?
