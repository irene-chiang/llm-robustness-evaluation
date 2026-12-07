# llm-robustness-evaluation
Systematic robustness evaluation of LLM (Qwen3.8-27B) sentiment classification (market direction of WSJ headlines) under meaning-preserving perturbations

Question: Is an LLM's classification invariant when the wording changes but the meaning does not?

Design: 899 original-perturbed WSJ headline pairs classified by Qwen3.8-27B (temperature 0, fixed seed 6).
Perturbation conditions: single token synonym substitution (noun / verb / adjective / adverb), entity replacement (contrast, meaning intentionally altered). and rephrasing from online- vs. print-editions of the WSJ. 
Metrics: label flip rate, total-variation distance of self-reported confidence, top two class margin.

Headline results: 
- 9.5% flip rate in single word part-of-speech perturbations suggesting the model is not invariant.
- Flips are genuine shifts, rather than noise as demonstrated by difference in total-variation distance between pairs where a flip occurred vs no flip occurred.
- LLM-as-judge audit (post-hoc) showed nearly all part-of-speech flips occurred in meaning-preserved pairs (true invariance failures), while all entity/rephrase flips occured in not-preserved pairs (justified response).

Contents: paper (NeurIPS template), dataset-generation and aggregation code, dataset, statistical analysis, figures
