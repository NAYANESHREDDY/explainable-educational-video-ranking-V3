# Conflicting Results & Version Reconciliation Report

## 1. Cohort Size & Run Drift: Oct 7 Manuscript Baseline (`CLEAN_0`) vs Dec 3 (`CLEAN_2`) vs Dec 4 (`V17`/`CLEAN_3`)

Multiple full pipeline executions produced slightly different live YouTube API retrieval counts, LLM teaching scores, and explanation generations:

| Metric / File | Oct 7 (`CLEAN_0` / `Audited`, Manuscript Baseline) | Dec 3 09:52 (`CLEAN_1`) | Dec 3 16:41 (`CLEAN_2`) | Dec 4 14:27 (`V17` / `CLEAN_3` Authoritative) |
|---|---|---|---|---|
| Phase 9 Cohort Size | **98 videos** (Bio 20, DS 19, Math 20, Phys 19, Prog 20) | 98 videos (Bio 19, DS 20) | 99 videos | **99 videos** (Bio 20, DS 20, Math 20, Phys 19, Prog 20) |
| Raw Comments Downloaded | 8,702 (314,004 metadata) | 8,431 | 8,627 | 8,424 (272,830 metadata) |
| Mean Duration (min) | 196.73 | 230.37 | 226.25 | 219.45 |
| Phase 12 Explanation `length_ok` | **4 / 10 (40%)** | 10 / 10 | 10 / 10 | **10 / 10 (100%)** |
| Phase 13 Full Hybrid `NDCG@5` | **0.482908** | 0.499101 | 0.503343 | **0.483343** |
| Phase 13 Full Hybrid `NDCG@10` | **0.603111** | 0.606066 | 0.611577 | **0.602668** |
| Phase 13 Full Hybrid `MAP@10` | **0.439775** | 0.444880 | 0.450022 | **0.437874** |
| Phase 13 Full Hybrid `MRR` | **0.666608** | 0.673957 | 0.674699 | **0.658407** |
| Phase 13 Full Hybrid `Recall@10` | **0.729956** | 0.721696 | 0.734697 | **0.733013** |
| Phase 13 Adaptive vs Fixed 50/50 | Not present | Not present | Present (`NDCG@10` diff +0.0206, p=0.0971) | **Present (`NDCG@10` diff +0.0107, p=0.3371)** |
| Phases 14–20 | Absent | Absent | Phase 16 Dec 3 file only | **ALL PRESENT (V17 + V18 + nb7)** |

### Reconciliation Decision
- **Authoritative Experimental Chain (`03_AUTHORITATIVE_EXPERIMENT_OUTPUTS`)**: The **Dec 4, 2026 (`V17` + `CLEAN_3` + `V18`)** run is selected as authoritative for consolidated experimentation because Phases 14, 15, 16, 17, 18, 19, and 20 were all computed directly on top of the Dec 4 V17/CLEAN_3 data and verified with SHA-256 manifests.
- **Manuscript Baseline Conflict (`01_ORIGINAL_SOURCE_VERSIONS/PREVIOUS_PROJECT_VERSION_2/JOURNAL_REVISION_CLEAN_0_Oct07_ManuscriptBaseline` & `Educational_Video_Ranking_Audited`)**: The latest manuscript draft (`Manscript _after revision1 (1).docx`) still reports numbers from the **Oct 7 (`CLEAN_0`)** run in Tables 2, 19, 22, 23, 26, and 27. Before final journal submission, manuscript tables must either be synchronized to the Dec 4 run (for internal consistency with Phases 14–20) or explicitly scope each experiment to its exact cohort/run! Both versions are preserved untouched.

## 2. Phase 16 Loose Downloads File vs V17 File
- `Downloads/phase16_holm_32_baseline_comparisons.csv` (Dec 3 17:31, 5,279 bytes, SHA-256 `f73c95d7...`) was computed on the Dec 3 (`CLEAN_2`) run.
- `VERSION_17/revision_phase13/phase16_holm_32_baseline_comparisons.csv` (Dec 4 14:29, 5,284 bytes, SHA-256 `035fa333...`) was computed on the Dec 4 (`V17`/`CLEAN_3`) run and matches `V18['holm']`. Both show **0 of 32** significant comparisons after Holm correction. V17 is authoritative; the Dec 3 file is preserved in `PREVIOUS_PROJECT_VERSION_2/downloads_loose_outputs/`.

## 3. Phase 18 Ephemeral Output & Reconstruction
- Cell 146 originally wrote `/content/revision_phase18_lambdamart_comparison/phase18_hybrid_vs_lambdamart_statistics.csv` (SHA-256 `571ed0b4...`) to ephemeral Colab `/content/` storage.
- After a runtime reset, Cell 218 (`ec=114`) reconstructed the table into `revision_phase18_recovered/` with an explicit recovery note.
- However, `VERSION_18/experiment_variables.pkl['result_df']` preserved the exact Cell 145 DataFrame (whose LF CSV matches SHA-256 `571ed0b4...`). Per Section 5 rules, Phase 18 is labelled **RECONSTRUCTED** (reconstructed from recorded Phase 11 & Phase 13 results without retraining LambdaMART).

## 4. Phase 10 vs Phase 13 Benchmark Coverage & Normalization
- Phase 10 evaluated 914 pairs across 54 topics (`lak2026_benchmark_eval.csv`) using content-only IQS with original normalization.
- Phase 13 evaluated **888 accessible pairs** across **841 accessible videos** (25 unique videos / 26 pairs unavailable on YouTube, 97.2% coverage). Verified in `nb7` Cells 187–196 & 219–228.

## 5. Unrelated File Detected in Downloads
- `Downloads/reviewer comments (1).docx` / `reviewer comments.docx` pertain to an unrelated *quantum MRI* manuscript and were **excluded** from `07_MANUSCRIPT_AND_REVIEWER_DOCUMENTS/`. The valid decision letter for this manuscript is `Revision 1 comments (1).docx`.
