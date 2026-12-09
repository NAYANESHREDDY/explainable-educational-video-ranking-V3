# Missing Evidence & Unsupported Claims Audit

1. **Human Educator / Learner Evaluation of Explanations (Phase 12B / 17, Reviewer #2 C5, Reviewer #3 C5)**:
   - Status: **MISSING / DEFERRED**.
   - Only automated grounding, numerical consistency, specificity, length compliance, and structural similarity audits (10 explanations) exist. No human usefulness, readability, trust, or pedagogical-value study was conducted.

2. **Direct Pedagogical Quality / Learner Outcome Ground Truth (Reviewer #2 C4, Reviewer #3 C3)**:
   - Status: **MISSING**.
   - The LAK 2026 external benchmark provides 914 binary `Accepted`/`Rejected` topic-resource relevance judgments, NOT pedagogical-quality scores or learner outcome gains.

3. **Completed Dual-Annotator Human Scores (Phase 9G)**:
   - Status: **PARTIAL / TEMPLATE ONLY**.
   - `phase9g_annotator1.csv`, `phase9g_annotator2.csv`, `phase9g_human_annotation_sheet.csv`, and `phase9g_annotation_codebook.csv` are annotation templates/sheets; no completed inter-annotator agreement (`kappa`) or scored human-ranking dataset is present.

4. **Standalone Colab Drive CSVs for Phases 18, 19, 20**:
   - Status: **NOT SUPPLIED IN BACKUP ZIP, RECOVERED FROM V18 CHECKPOINT**.
   - Original Drive folders `JOURNAL_REVISION_BACKUP/revision_phase19_component_statistics/` and `revision_phase20_error_analysis/` and ephemeral `/content/revision_phase18_lambdamart_comparison/` were not inside `NAYANESH_COMPLETE_EXPERIMENT_BACKUP_20261204_180624.zip`.
   - All 7 CSVs were deterministically extracted from `VERSION_18/experiment_variables.pkl` and verified **byte-for-byte** against the SHA-256 hashes recorded in `NLP_REVISION_v17_LAK_HYBRID_COMPLETE (7).ipynb` Cells 146, 175, 185.

5. **SBERT Standalone Baseline (Reviewer #1/#2 Round 1)**:
   - Status: **NOT IMPLEMENTED** (E5-base-v2 and DPR are implemented; BM25, RankNet, LambdaMART, and Popularity are implemented, but not a separate `sentence-transformers` SBERT baseline).

6. **Unfixed Manuscript Items (Reviewer #2 C8-C10, Reviewer #3 C6-C9)**:
   - Current manuscript still lists `Availability of Data and Materials` without explicit verified URLs (or "Not applicable" in an earlier section), retains unrelated legal-RAG references (Refs [1]-[3], [7], [15]), has incorrect author initials in some references (e.g., Karpukhin/Izacard), has wrong Section 3.6 cross-references (`4.12`/`4.13`), and retains an irrelevant `Ethical Approval` sentence ("assess ethical alignment with human values").
