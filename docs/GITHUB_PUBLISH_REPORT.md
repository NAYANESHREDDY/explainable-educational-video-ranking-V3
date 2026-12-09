# GitHub Publishing & Security Remediation Report

- **GitHub Repository URL:** `https://github.com/NAYANESHREDDY/new_repo_keep_a_good_name`
- **Repository Visibility:** Private (configured by owner; not modified to public)
- **Publishing Date:** `2026-12-09`
- **Local Consolidated Repository:** `C:\Users\ch.nayanesh reddy\.gemini\antigravity\scratch\explainable-educational-video-ranking`

---

## 1. Pre-Push Security Remediation Summary

During the initial push attempt, GitHub Push Protection (`GH013`) blocked unpushed commit `68c0351` due to an exposed Google Cloud / Gemini API key (`AQ.Ab8...`) inside disabled cell metadata (`cell[39]["metadata"]["legacy_source"]`, line 834) in `notebooks/NLP_REVISION_v16_FINAL_COMPLETE.ipynb`.

Per explicit authorization:
1. Replaced the `AQ.*` credential inside `cell[39]["metadata"]["legacy_source"]` of `notebooks/NLP_REVISION_v16_FINAL_COMPLETE.ipynb` with the placeholder `REDACTED_API_KEY`, preserving all `196` cells, code sources, outputs, execution order, and metadata intact.
2. Refreshed the notebook's SHA-256 entry in `results/CONSOLIDATED_FILE_INVENTORY.csv`.
3. Amended only the unpushed local `main` consolidation commit to **`c0fc837341a991c6e09eae6c8c29701afc748ac5`** and updated the unpushed tag **`v3.0-consolidated-master`** (`f6026e40a75d411ced586590acc1bbad9a74b511` -> `c0fc837341a991c6e09eae6c8c29701afc748ac5`).
4. Kept original repository histories (`archive/v2-oct07-audited` / `df1d726` and `legacy/v1-single-domain` / `0e65d89`) completely untouched without any history rewriting or force-push.
5. **Action Recommended for Account Owner:** Revoke/rotate the exposed `AQ.*` credential in Google Cloud / Google AI Studio if still active.

---

## 2. Branches & Tags Pushed

| Ref Type | Ref Name | Commit / Tag Object Hash | Target Commit | Provenance |
|---|---|---|---|---|
| Branch | `main` (v3.0 consolidation base) | `c0fc837341a991c6e09eae6c8c29701afc748ac5` | `c0fc837341a991c6e09eae6c8c29701afc748ac5` | `GH_NEW` (`df1d726`) + Dec 4 Phase 09–20 upgrade |
| Branch | `archive/v2-oct07-audited` | `df1d726caa78c3dca84e61002194f5dcba42555c` | `df1d726caa78c3dca84e61002194f5dcba42555c` | Untouched `GH_NEW` commit history (Oct 7 98-video cohort) |
| Branch | `legacy/v1-single-domain` | `0e65d8910115af2f4526dd58e2d4c16c4beb1ecb` | `0e65d8910115af2f4526dd58e2d4c16c4beb1ecb` | Untouched `GH_OLD` commit history (Phases 1–8 prototype) |
| Tag | `v1.0-initial-prototype` | `3b4c059b908047d3612fa72394ede80ced61d602` | `0e65d8910115af2f4526dd58e2d4c16c4beb1ecb` | `GH_OLD` historical milestone |
| Tag | `v2.0-oct07-audited` | `d2524b81c3a1204f60edf4215810f83b91da4bed` | `df1d726caa78c3dca84e61002194f5dcba42555c` | `GH_NEW` historical milestone |
| Tag | `v3.0-consolidated-master` | `f6026e40a75d411ced586590acc1bbad9a74b511` | `c0fc837341a991c6e09eae6c8c29701afc748ac5` | Sanitized v3.0.0 consolidated consolidation commit |

*(Note: A subsequent fast-forward documentation commit on `main` adds this `docs/GITHUB_PUBLISH_REPORT.md` file cleanly on top of `c0fc837` without altering `v3.0-consolidated-master` or any historical branch.)*

---

## 3. Secret Scan, Test & Experiment Verification Results

- **Full Git History Secret Scan (`git rev-list --objects --branches --tags`):**
  - Scanned `364` unique reachable Git blobs across `main`, `archive/v2-oct07-audited`, `legacy/v1-single-domain`, and all 3 tags for `AIza*`, `AQ.*`, Bearer tokens, GitHub PATs, AWS keys, private key blocks, and literal `api_key` assignments.
  - Result: **`0` actual secret hits**, **`0` blobs > 50 MB**.
  - Validated `notebooks/NLP_REVISION_v16_FINAL_COMPLETE.ipynb` parses cleanly as valid JSON (`196` cells, `REDACTED_API_KEY` present).
- **Automated Test Suite (`pytest tests/ -v`):** **`21 passed in 1.67s`** (`0` failed, `0` skipped).
- **Independent Experiment Verifiers:**
  - `experiments/verify_adaptive_alpha.py`: `[PASS]` Dec 4 Phase 9F (`n=99`, `max_alpha_err=8.327e-17`) and Dec 4 Phase 13 LAK (`n=888`, `max_alpha_err=8.327e-17`) using $\alpha_i = \text{ES}_i / (\text{ES}_i + k)$, $k = 5.0$.
  - `experiments/verify_sensitivity_and_iqs.py`: `[PASS]` Phase 9D FES (`max_err=1.110e-16`), Phase 9E IQS (`max_err=5.551e-17`), and Phase 14A/B/C sensitivity tables (`16`, `16`, `6` rows).
  - `experiments/verify_holm_corrections.py`: `[PASS]` Phase 16 (`0/32` Holm), Phase 18 RECONSTRUCTED (`0/8` Holm), Phase 19 (`0/24` Holm), Phase 20 paired AUC (`2/5` significant: `Hybrid vs engagement_strength` and `Hybrid vs fes_full`).
  - `experiments/verify_master_outputs.py`: `[PASS]` Dec 4 (`99`) vs Oct 7 (`98`) cohort manifests strictly separated, `phase_09 .. phase_20` populated, and Phase 18 explicitly labelled `RECONSTRUCTED`.

---

## 4. Excluded Files & Reasons

1. **Four Large Model Checkpoints (~1.81 GB):** `e5_model.pt` (`438.0 MB`), `qenc.pt` (`435.6 MB`), `cenc.pt` (`435.6 MB`), and `sentiment_model/model.safetensors` (`498.6 MB`) — excluded to respect repository size limits; exact SHA-256 checksums, sizes, and HuggingFace recovery instructions are preserved in `models/README.md`.
2. **Runtime Pickle Checkpoints:** `VERSION_17/experiment_variables.pkl` (`279.4 MB`) and `VERSION_18/experiment_variables.pkl` (`340.4 MB`) — SHA-256 checksums documented in `models/README.md`.
3. **Raw LAK SQLite DB & Upstream Clone:** `lak2026_benchmark/db.sqlite3` (`373.8 MB`, exceeds GitHub 100 MB limit) and third-party `lak2026_repo/` clone — SHA-256 documented in `data/benchmark/README.md`.
4. **Twelve Legacy API-Key Notebooks:** Historical notebooks containing hardcoded `AIza*` keys excluded for secret safety (retained locally in `MASTER_JOURNAL_REVISION_PROJECT`).
5. **ZIP Backups, Intra-Repo Duplicates, & Unrelated Files:** All `.zip` backups (`7+ GB`), `50` duplicated dataset files omitted from `results/`, and unrelated `Downloads/hybrid_failure_trace_40q_v2.py`.

---

## 5. Remaining Limitations & Issues

- **Phase 9G & Phase 17 Human Evaluation:** Codebook and blank annotation sheets exist, while completed dual-annotator labels and human usefulness evaluations remain missing (`docs/reproducibility/MISSING_EVIDENCE.md`).
- **Phase 18 Provenance:** Statistical comparisons (`phase18_hybrid_vs_lambdamart_statistics_RECONSTRUCTED.csv`) were reconstructed from Version 18 runtime state without standalone raw fold outputs on disk.
- **Full ML Retraining Dependencies:** `torch`, `transformers`, `statsmodels`, and `lightgbm` are specified in `requirements.txt` for full notebook retraining in Colab; local verification used `numpy`, `pandas`, `scipy`, `scikit-learn`, and `pytest` cleanly.
