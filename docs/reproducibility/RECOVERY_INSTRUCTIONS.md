# Runtime Recovery & Verification Instructions

## 1. Version 17 vs Version 18 Runtime Checkpoints

| Property | VERSION_17 (`20261204_145927`) | VERSION_18 (`20261204_180202`) |
|---|---|---|
| Environment | Python 3.13.16, PyTorch 2.14.1+cu130, Tesla T4 GPU, NumPy 2.4.6 | Python 3.13.18, PyTorch 2.14.1+cpu, CPU-only, NumPy 2.4.6 |
| `experiment_variables.pkl` | 279,389,231 bytes (266.45 MB), **830** variables | 340,434,824 bytes (324.66 MB), **1,089** variables (**12** skipped) |
| Total Checkpoint Size | ~2.12 GB (with weights, sentiment model, phase12/13 CSVs) | 340,451,119 bytes (**324.68 MB**) |
| Model Checkpoints | **4** (`e5_model.pt`, `qenc.pt`, `cenc.pt`, `ranknet.pt`) + `sentiment_model/` + `tokenizer/` | **0** separately saved model files |
| Optimizer Checkpoints | **1** (`ranknet_optimizer.pt`, 12,701 bytes) | **0** separately saved optimizer files |
| Experiment Artifacts | **69** CSV/JSON files (`revision_phase12/` = 27, `revision_phase13/` = 42) | **0** separately saved CSV/JSON artifact directories |
| RNG States Present | Yes (`rng_state.pkl`: `python_random`, `numpy_random`, `torch_cpu`, `torch_cuda`) | Yes (`rng_states.pt`: `python`, `numpy`, `torch_cpu`, `torch_cuda`) |
| SHA256SUMS Validation | **81 / 81** files verified (0 mismatches, 0 missing) | **3 / 3** files verified (0 mismatches, 0 missing) |
| Phases Represented | Phases 9–14, 16 (plus Phase 12 RankNet/DPR/explanations) | Phases 9–20 (loaded V17's 830 vars + added 261 Phase 15–20 vars) |

## 2. Critical Recoverability Limitations
1. **NumPy 2.x vs 1.x Pickle Incompatibility**: Both `experiment_variables.pkl` files were serialized with `numpy==2.4.6` (`numpy._core.*` and `numpy.random._pcg64.PCG64`). Unpickling under NumPy 1.x raises `ModuleNotFoundError: No module named 'numpy._core.numeric'` unless `numpy>=2.0` is installed (or `numpy._core` is aliased).
2. **PyTorch / scikit-learn / IPython Dependencies**:
   - `V17` and `V18` pickles reference `torch.torch_version.TorchVersion` and `sklearn==1.6.1` scalers/vectorizers (`StandardScaler`, `MinMaxScaler`, `TfidfVectorizer`).
   - `V18` additionally contains 13 external/main references (`IPython.core.getipython.get_ipython`, `__main__.calculate_topic_metrics`, `__main__.clean_ids`, `__main__.minmax`, `__main__.ndcg_at_10`, `__main__.normalize_topic`, `__main__.ranking_metrics`, `__main__.sentence_count`, `__main__.sha256_file`, `pathlib._local.PosixPath`, `statsmodels.stats.multitest.multipletests`).
3. **12 Skipped Variables in V18**: `exit`, `quit`, `ip` (`mpl_runner` locals), `f` (`TextIOWrapper`), and module objects (`pd`, `stats`, `glob`, `inspect`, `ast`, `time`, `scipy`, `re`) were skipped during pickling and must be re-imported on restore.
4. **POSIX Path Hardcoding**: Saved path strings and `PosixPath` objects point to Colab paths (`/content/...`, `/content/drive/MyDrive/...`). Code restored on Windows or another host must remap those paths to `MASTER_JOURNAL_REVISION_PROJECT`.
5. **Custom `__main__.RankNet` Class**: Loading `04_MODELS_AND_CHECKPOINTS/MODEL_WEIGHTS/ranknet.pt` requires defining the `RankNet` PyTorch `nn.Module` class in `__main__` (or loading `state_dict` directly).

## 3. Recommended Safe Recovery Workflow
1. Create a Linux/Colab or local Python 3.13 environment matching `ENVIRONMENT_REQUIREMENTS.txt` (`numpy==2.4.6`, `pandas==2.2.3`, `torch==2.14.1`, `transformers==5.24.0`, `sentence-transformers==5.7.0`, `scikit-learn==1.6.1`, `scipy==1.16.3`).
2. Verify SHA-256 checksums against `00_PROJECT_OVERVIEW/SHA256_MANIFEST.csv`.
3. For data-only inspection without GPU/Colab, read the authoritative CSV/JSON artifacts directly from `03_AUTHORITATIVE_EXPERIMENT_OUTPUTS/` and `06_STATISTICS_AND_VALIDATION/` rather than restoring the full runtime pickle.
