# Consolidated GitHub Repository Migration Report (v3.0.0)

**Project:** Explainable Educational Video Ranking Using Hybrid Semantic Intelligence and LLM-Assisted Engagement Analysis  
**Consolidated Master Repository:** Local Staging at `explainable-educational-video-ranking` (`v3.0.0`, awaiting user GitHub URL & push authorization)  
**Target Visibility:** Private  

---

## 1. Inspected Source Versions & Preserved Git Histories

| Source | Original Location / URL | Preserved Git Branch / Tag | Role in Consolidated Repository |
|---|---|---|---|
| **GH_OLD** | `https://github.com/NAYANESHREDDY/Semantic-Emotional-Hybrid-Video-Ranking-System` | Branch `legacy/v1-single-domain` (tag `v1.0-initial-prototype`) | Preserves 5 original commits (`5f5aa5e -> 0e65d89`); unique Phases 1–8 notebook copied to `notebooks/student_engagement_prediction_ranking_v1.ipynb`. |
| **GH_NEW** | `https://github.com/NAYANESHREDDY/Semantic-Emotional-Hybrid-Video-Ranking-System-New` | Branch `archive/v2-oct07-audited` (tag `v2.0-oct07-audited`) | Foundation for `main` (`d1c3eb1 -> df1d726`); preserved untouched in its branch/tag with Oct 7 `98`-video cohort data & results. |
| **MASTER_JOURNAL_REVISION_PROJECT** | Local audited master directory (`1,500` files, `10,064.12 MB`) | Integrated into `main` (`v3.0-consolidated-master`) | Supplied authoritative Dec 4 Phases 09–20 outputs, 237-cell `v17 (7)` notebook, `v16` notebook, dataset cohorts, statistical tables, lightweight checkpoints, manuscript & reviewer files. |

---

## 2. Integrated Components & Code Fixes on `main`

1. **Core Package (`src/`):** Upgraded from `GH_NEW` (`v2.0.0` -> `v3.0.0`):
   - **Critical Fix (`src/hybrid_ranking.py`):** Corrected `compute_adaptive_alpha` from `np.clip(es / k, 0.0, 1.0)` to $\frac{\text{ES}_i}{\text{ES}_i + k}$ ($k = 5.0$), verified to $\le 8.33 \times 10^{-17}$ against `NLP_REVISION_v17_LAK_HYBRID_COMPLETE_FULL.ipynb` (Cell 17 & Cell 79), Dec 4 Phase 9F (`n=99`), and Dec 4 Phase 13 LAK (`n=888`).
   - **Cohort Separation (`src/config.py`, `configs/config.yaml`):** Configured `INTERNAL_FROZEN_COHORT_SIZE = 99` (`data/cohorts/dec04_99`) separately from `OCT07_BASELINE_COHORT_SIZE = 98` (`data/cohorts/oct07_98_manuscript_baseline`).
   - **Holm-Bonferroni Support (`src/significance.py`):** Added `holm_bonferroni_correction()` matching step-down Holm adjustment used in Phases 16, 18, 19, and 20.
2. **Verification Scripts (`experiments/`):** Added `verify_adaptive_alpha.py`, `verify_sensitivity_and_iqs.py`, `verify_holm_corrections.py`, and `verify_master_outputs.py`.
3. **Notebooks (`notebooks/`):** Kept only secret-free canonical notebooks (`NLP_REVISION_v17_LAK_HYBRID_COMPLETE_FULL.ipynb`, `NLP_REVISION_v17_LAK_HYBRID_86CELL_OCT07.ipynb`, `NLP_REVISION_v16_FINAL_COMPLETE.ipynb`, `student_engagement_prediction_ranking_v1.ipynb`).
4. **Authoritative Results (`results/dec04_authoritative/`):** Deduplicated against `data/`, organized into `phase_09`..`phase_20` plus `runtime_v18/`, with Phase 18 explicitly labelled `RECONSTRUCTED`.
5. **Manuscript & Documentation (`manuscript/`, `docs/`):** Preserved all 7 `.docx` manuscripts, decision letters, and response letters alongside full provenance, phase coverage matrix, reviewer evidence mapping, bug fix log, and conflicting results documentation.

---

## 3. Excluded Files & Reasons

1. **Notebooks with Hardcoded Google API Key (`AIzaSyAZ20hj...`) — 12 legacy notebooks excluded:** Early `NLP_PUBLIC*.ipynb`, `Copy of NLP_PUBLIC*.ipynb`, `NLP*.ipynb`, `NLP_PUBLIC_JOURNAL_REVISION*.ipynb` excluded for secret safety (all preserved locally in `MASTER_JOURNAL_REVISION_PROJECT`).
2. **Four Large Model Weight Binaries (~1.81 GB total) excluded from Git:** `e5_model.pt` (`438.0 MB`), `qenc.pt` (`435.6 MB`), `cenc.pt` (`435.6 MB`), and `sentiment_model/model.safetensors` (`498.6 MB`). Exact SHA-256 checksums, byte sizes, model identifiers, and HuggingFace recovery instructions are recorded in `models/README.md`.
3. **Runtime Pickle Dumps & RNG Files excluded:** `VERSION_17/experiment_variables.pkl` (`279.4 MB`) and `VERSION_18/experiment_variables.pkl` (`340.4 MB`). SHA-256 checksums preserved in `models/README.md`.
4. **Raw LAK SQLite Database & Third-Party Clone excluded:** `lak2026_benchmark/db.sqlite3` (`373.8 MB`, exceeds GitHub 100 MB limit) and third-party `lak2026_repo/` clone excluded (SHA-256 & accessible CSVs preserved in `data/benchmark/` and `data/benchmark/README.md`).
5. **ZIP Archives & Intra-Repo Duplicates excluded:** All `.zip` backups (`7+ GB`) and `50` byte-identical dataset files already stored under `data/` were omitted from `results/`.
6. **Unrelated File in Downloads excluded:** `hybrid_failure_trace_40q_v2.py` belongs to an unrelated SVA-GRAG 40Q project and was excluded.

---

## 4. Validation Results & Remaining Gaps / Unresolved Items

- **Automated Test Suite (`pytest tests/ -v`):** **21 passed** (`0 failed, 0 skipped`).
- **Verification Scripts (`experiments/verify_*.py`):** All 4 scripts passed (`max_alpha_err = 8.327e-17`, `0/32` Phase 16, `0/8` Phase 18 RECONSTRUCTED, `0/24` Phase 19, `2/5` Phase 20 paired AUC, Dec 4 / Oct 7 cohort separation verified).
- **Unresolved Items / Limitations Preserved Transparently:**
  - **Phase 9G / Phase 17 Human Evaluation:** Annotation codebook and blank sheets exist (`data/cohorts/dec04_99/processed/phase9g_human_annotation/`), but completed dual-annotator scores and human usefulness study remain missing (`docs/reproducibility/MISSING_EVIDENCE.md`).
  - **Phase 18 Provenance:** Recorded statistics were reconstructed in Colab (`_RECONSTRUCTED`); raw LambdaMART fold predictions for Phase 18 were not saved separately on disk.
  - **Raw Scraping / LLM Inference Pipeline:** Full end-to-end YouTube Data API & Gemini inference notebooks remain preserved in `notebooks/`; `src/` provides modular scoring, ranking, evaluation, and statistical testing modules rather than live scraping CLI scripts.
  - **Optional Dependencies in Local Python:** `pytest`, `numpy`, `pandas`, `scipy`, `scikit-learn` verified locally; `statsmodels`, `torch`, `transformers`, `lightgbm` are listed in `requirements.txt` for Colab/full ML reproduction (`src/significance.py` includes an exact pure-NumPy Holm-Bonferroni implementation).
