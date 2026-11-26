# Equipe 05 — Fase 1

Integrantes:
- Arthur Fernandes Vieira - 123110808
- Heitor de Souza Alves - 123110811
- João Victor da Silva Limeira - 123110431
- Maria Luiza Galdino Medeiros - 123110614

ID: equipe_05

Configurações comparadas: veja `resultados_dev/comparison.csv`.

Configuração final e justificativa: `portuguese`, k1 = 1.2, b = 0.9 (lexico_v5)**, a de maior nDCG@10 (métrica principal) e também de maior MRR@10.

Justificativa:
- **Recall@100 é idêntico (0,9667) em todas as configurações:** os parâmetros BM25 não mudam *quais* documentos entram nos 100 primeiros, apenas a ordem no topo. Por isso a decisão se baseia em nDCG@10 e MRR@10.
- **Direção consistente dos resultados:** v3 (k1 alto, b baixo) foi a pior (-0,017 nDCG vs. baseline), enquanto v4 (k1 menor) e v5 (b maior) superaram o baseline. O corpus WebFAQ é composto por respostas curtas de FAQ: a repetição de um termo agrega pouca evidência adicional (favorece k1 baixo) e documentos mais longos tendem a casar com mais termos da consulta por acaso (favorece b alto, que os penaliza).
- **Por que v5 e não v4:** v5 teve o melhor nDCG@10 e MRR@10; manteve k1 no padrão, alterando um único parâmetro em relação ao baseline, o que torna o efeito atribuível a `b`.
- **Magnitude:** o ganho de v5 sobre o baseline é pequeno (+0,0027 nDCG@10; +0,0133 MRR@10) e sobre v4 menor ainda (+0,0008). Com apenas 30 consultas, não afirmamos significância estatística; a conclusão robusta é a direção (evitar k1 alto/b baixo), e v5 é a melhor estimativa pontual.

Comando de reprodução, a partir da raiz do pacote: `python entregas/equipe_05_phase1_solution/run.py --data data/dev --out resultados/check_fase1 --index ri-equipe_05-check-fase1`

Dificuldades conhecidas:
- Apenas 30 consultas de desenvolvimento: diferenças na 3ª casa decimal não são conclusivas.
- `judged@10` é baixo (~9% no experimento medido): documentos recuperados e não julgados contam como não relevantes, o que pode subestimar as métricas de todas as configurações.

