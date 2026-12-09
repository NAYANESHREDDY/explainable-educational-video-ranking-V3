# Explainable Educational Video Ranking Using Hybrid Semantic Intelligence and LLM-Assisted Engagement Analysis

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Version](https://img.shields.io/badge/version-3.0.0-blue.svg)](configs/config.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An audited, reproducible, and explainable ranking framework for educational video search (prepared for *Multimedia Tools and Applications* journal revision). The system adaptively combines query-aware audience engagement evidence (`FES`) with intrinsic pedagogical quality signals (`IQS`), validated across an internal 5-domain YouTube cohort and the external **LAK 2026 expert-annotated benchmark** (Phases 9–20).

---

## 1. Unified Architecture & Corrected Adaptive Fusion

```text
                       ┌────────────────────────────────────┐
                       │   YouTube Search / LAK 2026 Query  │
                       └──────────────────┬─────────────────┘
                                          │
                 ┌────────────────────────┴────────────────────────┐
                 ▼                                                 ▼
 ┌───────────────────────────────┐                 ┌───────────────────────────────┐
 │   Audience Engagement (FES)   │                 │    Intrinsic Quality (IQS)    │
 │  - E5 Query-Comment Filtering │                 │  - Title/Desc Semantic Align  │
 │  - CardiffNLP RoBERTa Sent.   │                 │  - Duration Depth Proxy       │
 │  - Emotional Var. Consistency │                 │  - Type-Token Ratio (TTR)     │
 │  - Normalized Like/Comm Count │                 │  - Gemini 3.5 Teaching Score  │
 └───────────────┬───────────────┘                 └───────────────┬───────────────┘
                 │                                                 │
                 │       ┌──────────────────────────────────┐      │
                 └──────►│      Adaptive Hybrid Fusion      │◄─────┘
                         │  ES_i = ln(1 + C_rel_i)          │
                         │  alpha_i = ES_i / (ES_i + k)     │  (k = 5.0)
                         │  Hybrid_i = alpha*FES + (1-a)*IQS│
                         └────────────────┬─────────────────┘
                                          ▼
                         ┌──────────────────────────────────┐
                         │  Ranked Educational Videos +     │
                         │  Evidence Grounding & Audit      │
                         └──────────────────────────────────┘
```

> **Note on `v3.0.0` Alpha Fix:** In the consolidated audit (`docs/BUG_FIX_LOG.md`, Issue 5), `src/hybrid_ranking.py`, `configs/config.yaml`, and `tests/test_components.py` were aligned to $\alpha_i = \frac{\text{ES}_i}{\text{ES}_i + k}$ ($k = 5.0$), verified to machine precision ($\le 8.33 \times 10^{-17}$) against both the authoritative notebooks and all empirical Phase 9F (`n=99`, `n=98`) and Phase 13 (`n=888`) CSV outputs.

---

## 2. Repository Structure & Git History Preservation

### Branches & Historical Tags
- `main` (**v3.0.0**): Unified repository built on `GH_NEW`, upgraded with Dec 4 authoritative Phase 09–20 outputs, fixed adaptive alpha, expanded validation suite, manuscript documents, and full provenance docs.
- `archive/v2-oct07-audited` (`tag: v2.0-oct07-audited`): Full preserved Git commit history (`d1c3eb1 -> df1d726`) of `Semantic-Emotional-Hybrid-Video-Ranking-System-New` (Oct 7 `98`-video snapshot).
- `legacy/v1-single-domain` (`tag: v1.0-initial-prototype`): Full preserved Git commit history (`5f5aa5e -> 0e65d89`) of `Semantic-Emotional-Hybrid-Video-Ranking-System` (Phases 1–8 single-domain prototype).

### Directory Layout (`main`)
```text
├── configs/                 # config.yaml (v3.0.0) and .env.example template
├── data/
│   ├── cohorts/
│   │   ├── dec04_99/        # Dec 4 authoritative 99-video cohort (Phases 9A-9G)
│   │   └── oct07_98_manuscript_baseline/  # Strictly separated Oct 7 98-video raw manifest
│   └── benchmark/           # LAK 2026 accessible evaluation (888 pairs / 54 topics / 841 videos)
├── docs/                    # Reproducibility matrix, provenance, bugfix log, migration report
├── experiments/             # Independent Python verification scripts (Phases 9-20)
├── manuscript/              # Latest manuscripts, prior drafts, decision & response letters
├── models/                  # Lightweight RankNet checkpoints, tokenizers, SHA-256 recovery manifest
├── notebooks/               # Clean secret-free notebooks (v17 Full 237-cell, v17 86-cell, v16, v1)
├── results/
│   ├── CONSOLIDATED_FILE_INVENTORY.csv
│   └── dec04_authoritative/ # Phases 09-20 outputs (Phase 18 explicitly labelled RECONSTRUCTED)
├── src/                     # Core Python modules (config, preprocessing, fes, iqs, hybrid_ranking, evaluation, significance)
└── tests/                   # Automated pytest validation & integrity suite
```

---

## 3. Cohort Separation & Key Provenance Rules

1. **Dec 4 (`99` videos) vs. Oct 7 (`98` videos):** Experimental outputs from the two cohorts are **never mixed**. Authoritative Phase 09–20 outputs on `main` correspond to the Dec 4 run (`Biology: 20, Data Science: 20, Mathematics: 20, Physics: 19, Programming: 20`) plus `888` accessible LAK pairs (`54` topics, `841` unique videos). The earlier Oct 7 `98`-video manifest (`Data Science: 19, Physics: 19`) is preserved separately in `data/cohorts/oct07_98_manuscript_baseline/` and on `archive/v2-oct07-audited`.
2. **Phase 18 `RECONSTRUCTED` Status:** `results/dec04_authoritative/phase_18/` contains statistics reconstructed from recorded Version 18 runtime results and is explicitly labelled `RECONSTRUCTED` (`0/8` significant after Holm-Bonferroni).
3. **Excluded Large Files & Secrets:**
   - **API Keys:** Legacy notebooks containing hardcoded credentials are excluded; all tracked files and commit history are verified free of secrets.
   - **Large Weights (~1.81 GB):** `e5_model.pt`, `qenc.pt`, `cenc.pt`, and `sentiment_model/model.safetensors` are excluded from Git; exact SHA-256 checksums and HuggingFace recovery instructions live in [`models/README.md`](models/README.md).
   - **Database & Runtime Dumps:** `db.sqlite3` (~356.5 MB) and runtime `.pkl` state dumps are excluded (see [`data/benchmark/README.md`](data/benchmark/README.md)).

---

## 4. Verification & Reproducibility Commands

```bash
# 1. Run full unit & integration test suite
pytest tests/ -v

# 2. Verify Phases 9-20 mathematical formulas, Holm corrections, & output separation
python experiments/verify_adaptive_alpha.py
python experiments/verify_sensitivity_and_iqs.py
python experiments/verify_holm_corrections.py
python experiments/verify_master_outputs.py
```

### Summary of Authoritative Findings (Phases 16–20, Dec 4 Run)
- **Phase 16 (32 baseline tests):** `0 / 32` Hybrid vs `{BM25, E5, DPR, RankNet}` comparisons significant after Holm-Bonferroni correction.
- **Phase 18 (`RECONSTRUCTED`, 8 tests):** `0 / 8` Hybrid vs LambdaMART comparisons significant after Holm correction.
- **Phase 19 (24 component tests):** `0 / 24` Hybrid vs `{Semantic, IQS-only, FES-only}` comparisons significant after Holm correction (Semantic leads on 8/8 raw means; IQS-only exceeds Hybrid on 6/8; Hybrid exceeds FES-only on 8/8 raw means).
- **Phase 20 (Paired AUC):** Hybrid significantly outperforms `fes_full` (`p_holm = 0.0203`) and `engagement_strength` (`p_holm = 0.0011`) after Holm correction, but not `semantic_alignment` (`p_holm = 0.0680`), `intrinsic_quality_score` (`p_holm = 0.3707`), or `teaching_score` (`p_holm = 0.0549`).
