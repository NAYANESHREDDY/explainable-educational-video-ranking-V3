# Master Project Summary

## Consolidation Status
All supplied source versions, runtime checkpoints (Version 17 and Version 18), earlier project versions (GitHub old & new, Oct 7 audited baseline, Dec 3 intermediate runs), notebooks, datasets, statistical outputs, and reviewer/manuscript documents have been consolidated into `MASTER_JOURNAL_REVISION_PROJECT` with zero modifications to any original file.

## Key Audit Findings
1. **Version 17 vs Version 18**: Version 17 (`20261204_145927`) holds all 4 model weights (`e5_model.pt`, `qenc.pt`, `cenc.pt`, `ranknet.pt`), `sentiment_model/`, `tokenizer/`, `ranknet_optimizer.pt`, `rng_state.pkl`, 830 serialized variables, and 69 CSV/JSON files (`revision_phase12` & `revision_phase13` including Phase 14 & Phase 16), with **81/81 SHA-256 verified**. Version 18 (`20261204_180202`) holds **1,089 serialized variables** (12 skipped), `rng_states.pt`, `environment_manifest.json`, **3/3 SHA-256 verified** (324.68 MB), **0** model files, and **0** optimizer files, and adds all **Phase 15–20** DataFrames.
2. **Phase 18–20 Recovery from V18**: Standalone Phase 18–20 Drive/Colab CSVs were absent from the backup ZIP, but extracting the DataFrames from `V18/experiment_variables.pkl` reproduced the **exact SHA-256 hashes** logged in `NLP_REVISION_v17_LAK_HYBRID_COMPLETE (7).ipynb` Cells 146, 175, and 185. Phase 18 is explicitly labelled **RECONSTRUCTED**.
3. **Critical Manuscript-vs-Experiment Mismatch**: The latest manuscript draft (`Manscript _after revision1 (1).docx`) still reports the **Oct 7 (`CLEAN_0`)** 98-video numbers (`NDCG@10=0.6031`, `4/10` explanation `length_ok`) while Phases 14–20 belong to the **Dec 4 (`V17`/`V18`)** 99-video run (`NDCG@10=0.6027`, `10/10` explanation `length_ok`). Both are preserved and documented in `08_REPRODUCIBILITY/CONFLICTING_RESULTS.md`.
4. **Statistical Findings Verified**:
   - Phase 16: **0 of 32** baseline comparisons significant after Holm correction.
   - Phase 18 (RECONSTRUCTED): **0 of 8** Hybrid vs LambdaMART comparisons significant after Holm correction.
   - Phase 19: **0 of 24** Hybrid vs component comparisons significant after Holm correction; `Semantic` highest raw mean on 8/8 metrics; `IQS-only` > `Hybrid` on 6/8; `Hybrid` > `FES-only` on 8/8.
   - Phase 20: Hybrid significantly outperforms `fes_full` (`p_holm=0.02027`) and `engagement_strength` (`p_holm=0.00112`) in paired topic-level AUC, but NOT `semantic_alignment` or `intrinsic_quality_score` (**2/5** significant).
5. **Readiness for Manuscript Revision**: **READY FOR MANUSCRIPT REVISION** with clear guardrails: synchronize manuscript tables to the Dec 4 run (or explicitly scope cohort runs), clean up the unrelated legal-RAG references and ethics statement, add the RankNet GroupKFold protocol (Phase 15), add Phase 14 weight sensitivity & Phase 16/18/19/20 statistical findings, and retain conservative claims (especially regarding E5 superiority and deferred human evaluation).
