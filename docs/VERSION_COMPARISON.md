# Version Comparison

| Version | Timestamp | Cohort Size | Phases Covered | Storage Type | Key Notes |
|---|---|---|---|---|---|
| `PREVIOUS_PROJECT_VERSION_1` | Feb–Sep 2026 | Single-query Python (~25 videos) | Phases 1–8 | GitHub + `.ipynb` | Original baseline system before external benchmark |
| `PREVIOUS_PROJECT_VERSION_2` (`CLEAN_0` / `Audited`) | Oct 7, 2026 | 98 videos (5 domains) + 841/888 LAK | Phases 9–13 | Folder + GitHub + ZIP | **Matches current manuscript Tables 2, 19, 22, 26** |
| `JOURNAL_REVISION_CLEAN (2).zip` | Dec 3, 2026 16:41 | 99 videos (5 domains) + 841/888 LAK | Phases 9–13 (+13D-1) | ZIP | Intermediate Dec 3 run (`NDCG@10=0.611577`); fed loose `Downloads/phase16` CSV |
| `VERSION_17` + `CLEAN (3)` | Dec 4, 2026 14:59 | 99 videos (5 domains) + 841/888 LAK | Phases 9–14, 16 | Runtime checkpoint + weights + ZIP | **81 SHA-256 verified files**, 830 pkl vars, 4 models, optimizer, RNG |
| `VERSION_18` + `nb7` | Dec 4, 2026 18:02 / Dec 7 | Same Dec 4 cohort | Phases 9–20 | Runtime checkpoint (324.68 MB) + `.ipynb` | **1,089 pkl vars** (12 skipped), 0 model files, 0 optimizer files; holds Phase 15–20 DataFrames |
