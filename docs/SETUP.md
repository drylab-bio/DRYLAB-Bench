# Setup

This guide starts after your access request has been approved. It installs the
gated bundle and prepares the data and model assets needed by the benchmark.

## 1. Download the gated bundle

```bash
pip install -U huggingface_hub
hf auth login
hf download drylab-bench/benchmark \
  --repo-type dataset --local-dir drylab-bench
cd drylab-bench
```

The bundle contains a complete source tree, a built wheel, documentation, and
the evidence manifest.

## 2. Python environment

```bash
conda env create -f environment.yml
conda activate drylab-bench
python -m pip install -e .
```

Alternatively, install the wheel from `dist/`:

```bash
python -m pip install dist/drylab_bench-1.0.0-py3-none-any.whl
```

Run commands from the bundle root so the CLI can find `configs/`.

`environment.yml` installs the neural stack required by `sequence_plm` and the
evaluator's ESM-2 component (`torch>=2.13.0`, `transformers>=4.48.0,<5.0.0`).
Keep `transformers<5`: 5.x removes `EsmForMaskedLM` and preflight reports a
FAIL. ProteinGym's Parquet shards are read via `pyarrow`, which is included in
`environment.yml` and `requirements.txt`.

**No-GPU users (Linux):** `torch` is in the `pip:` section of
`environment.yml` and is resolved by the pip index (PyPI), not by conda-forge
(conda-forge's linux-64 repodata does not ship torch). The default pip index
resolves it to the CUDA build on Linux (large download and needs GPU drivers).
Follow this order on a CPU-only machine; note that `pyproject.toml` also
declares `torch>=2.13.0`, so running `pip install -e .` before a torch is
present will pull the CUDA build back:

1. remove `torch>=2.13.0` from the pip list in `environment.yml` before
   `conda env create`;
2. after `conda env create -f environment.yml` and activation, install the
   CPU-only `torch` first from the official CPU wheel index (the default index
   resolves to the CUDA build):

   ```bash
   # pin the CPU version verified for this benchmark (version is 2.13.0; the
   # CPU marker is in the wheel filename, so do NOT write +cpu)
   python -m pip install "torch==2.13.0" \
     --index-url https://download.pytorch.org/whl/cpu

   # or let pip pick the latest version on the official CPU index (2.16.0):
   python -m pip install "torch>=2.13.0" \
     --index-url https://download.pytorch.org/whl/cpu
   ```

   That index serves cp310–cp315 wheels for Linux x64/arm64, macOS, and
   Windows; pip selects the matching platform automatically. Preview with
   `python -m pip install "torch==2.13.0" --index-url https://download.pytorch.org/whl/cpu --dry-run`
   (add `-I` to ignore installed packages): pip may print
   `Would install ... torch-2.13.0+cpu` — the `+cpu` is the CPU wheel's local
   version suffix; keep the requirement itself as `torch==2.13.0` (**do not
   write `+cpu` in the requirement**).
3. then run `python -m pip install -e .` (the installed CPU `torch` satisfies
   `pyproject.toml`, so pip will not reinstall the CUDA build), or use
   `python -m pip install -e . --no-deps` to skip dependency resolution
   (`environment.yml` already installed everything else). Check that no CUDA
   build was mixed in: `python -c "import torch; print(torch.__version__)"`
   should show `2.13.0` or `2.13.0+cpu` (a CPU build), not a `+cu<digits>` CUDA
   build; preflight reports `torch` importable with `device: auto` falling
   back to CPU.

The one-command `python scripts/setup.py` runs `conda env create` +
`pip install -e .`; no-GPU users should use the manual steps above instead
(then run `python scripts/setup.py --data-only` for data). `sequence_plm` /
ESM-2 run on CPU (`device: auto` falls back to cpu), only slower.

Requirements: Python 3.10+, at least 16 GB RAM for the full tool stack, and
enough disk for ProteinGym, ViroGym, ESM weights, and the evidence bundle.

## 3. API configuration

```bash
cp .env.example .env
# edit .env
source .env
```

The default provider is an OpenAI-compatible endpoint:

```bash
export OPENAI_BASE_URL=https://your-endpoint.example/v1
export OPENAI_API_KEY=...
```

Provider profiles live in `configs/providers/`. API keys are referenced from
the environment; never put literal keys in YAML.

## 4. Data and assets

### ProteinGym (required)

```bash
python -m drylab_bench.download_datasets --data-dir ./data
```

### ViroGym (required)

ViroGym is distributed at <https://github.com/GSK-AI/viroGym>. Its upstream
repository does not carry an explicit redistribution license, so it is not
redistributed in the gated bundle. Review the upstream terms, then obtain it
and place the upstream `data/` subdirectory contents under `data/ViroGym/`:

```bash
# recommended: the bootstrap helper copies the upstream data/ subdirectory
python scripts/bootstrap_assets.py --profile runtime --download-data \
    --virogym-source https://github.com/GSK-AI/viroGym --yes

# or manually: the upstream repo keeps DMS/ under data/
git clone https://github.com/GSK-AI/viroGym /tmp/viroGym
cp -R /tmp/viroGym/data/. data/ViroGym/
```

`--virogym-source` also accepts a local directory: pass the upstream repo root
or its `data/` subdirectory. Passing `--virogym-source <dir>` on its own (without
`--download-data`) installs only ViroGym.

Expected layout (do not move or restructure files under `data/ViroGym/`):

```text
data/ViroGym/
├── DMS/
│   ├── benchmark.csv          # assay index (required)
│   └── cleaned_benchmark/     # per-assay CSVs used by the scenarios
├── neutralization/            # optional/legacy assays
└── GISAID/                    # optional assays
```

Validate the data and write the index:

```bash
python -m drylab_bench.data_prep --data-dir ./data
```

### Biological-tool evidence

The gated bundle provides the evidence manifest. Install the canonical bundle
with:

```bash
python scripts/bootstrap_assets.py --profile runtime \
  --evidence evidence/bt_evidence/bt_evidence_2026-11-20.tar.gz --yes
```

The bundle includes Swiss-Prot/MMseqs, GFF annotations, ProteinMPNN structure
scores, phenotype tables, and `wt_sequences.json`. FoldX caches, raw PDBs, and
GT-training artifacts are not included; see `THIRD_PARTY_NOTICES.md`.

### BDT assets (optional)

The gated bundle includes the EVOLVEpro / VIRAL assets:

```bash
python scripts/bootstrap_assets.py --profile bdt \
  --install-bdt evidence/bdt/bdt_assets_2026-11-20.tar.gz --yes
bash scripts/setup_bdt_env.sh
```

The archive installs an oracle arm (`bdt_gt`, GT-trained) and a zero-shot arm
(`bdt_zeroshot`). The oracle is a leakage ceiling, not a fair benchmark score.
See [BDT.md](BDT.md) and [BDT_LEAKAGE.md](BDT_LEAKAGE.md).

### ESM weights and in-silico assets

```bash
python scripts/download_insilico_models.py
```

This downloads the ESM-1v 5 seeds into `data/insilico/esm1v_models/`, fetches
the EVE TP53 predictions into `data/insilico/EVE_TP53_predictions.csv`, and
downloads ESM-2 into `data/insilico/esm2_t33_650M_UR50D/` (loaded offline by the
evaluator).  The canonical HF model namespace is now
`biohub/esm2_t33_650M_UR50D` (the old `facebook/esm2_t33_650M_UR50D` is a 307
redirect). Review the upstream terms before use.

Slow networks should use the parallel segmented transfer (HTTP Range chunks +
resume + per-file LFS SHA256 verification; default 8 workers, 8 MB chunks —
5–10x faster and does not stall like the single-stream Xet path):

```bash
python scripts/download_insilico_models.py --workers 8 --chunk-size-mb 8
python scripts/download_insilico_models.py --dry-run   # plan only
python scripts/download_insilico_models.py --verify-existing  # explicit full re-hash
python scripts/download_insilico_models.py --transport xet   # old Xet fallback
```

By default a rerun trusts an existing `<file>.verified.json` marker (avoiding a
2.6 GB rehash every time). Add `--verify-existing` to ignore markers and
re-verify the full LFS SHA256; non-LFS small files are verified against the
Hub tree's `blob_id` (git-sha1).

An in-progress file keeps a `<file>.parts/` workspace (`meta.json` plus per-chunk
`.done` markers). Re-running the same command resumes only the missing chunks;
an interrupted file is never reported as complete. After a successful download
the LFS SHA256 is verified and a `<file>.verified.json` marker is written
(non-LFS small files verify size); preflight also rejects leftover `*.parts/`,
preallocated sparse shells, and mismatched markers. If preflight still reports a
seed incomplete, remove that seed directory and rerun:

```bash
rm -rf data/insilico/esm1v_models/esm1v_t33_650M_UR90S_1
python scripts/download_insilico_models.py
```

### MMseqs2

The runtime evidence bundle already includes the Swiss-Prot/MMseqs database
(`data/bt_evidence/sprotDB*`); no database build or download is needed for the
runtime profile. Install the MMseqs2 binary only:

```bash
python scripts/install_mmseqs.py
# or place a static build under .tools/mmseqs/
```

By default the installer pins GitHub release `20-ae60e` (built from commit
`ae60ef6`; the Linux AVX2 archive is SHA256-verified), instead of the mutable
`mmseqs.com/latest/` endpoint, so reruns are reproducible. Pass
`--release latest` only when you explicitly want the unpinned latest build.

The `evolution_msa` tool reads `./data/bt_evidence/sprotDB` by default, or
`$DRYLAB_MMSEQS_DB` when set. On shared filesystems, MMseqs may fail with
`Cannot open index file`; copy the included database to local disk:

```bash
# Optional: copy data/bt_evidence/sprotDB* to <destination>
# (<destination> is a local directory; default: /tmp/drylab_bench_mmseqs)
bash scripts/prepare_mmseqs_db.sh /path/on/local/disk
export DRYLAB_MMSEQS_DB=/path/on/local/disk/sprotDB
```

The script prints the exact `export` line. Rebuilding the database from
Swiss-Prot FASTA is only part of the recompute profile; see
[RECOMPUTE.md](RECOMPUTE.md).

### ToxinPred3 (required, GPL-3.0)

The main benchmark requires the toxin tool, so the derived tree file is
required (it is not redistributed in the bundle). Obtain ToxinPred3 under its
GPL terms and export the trees locally after accepting them:

```bash
bash scripts/install_toxinpred3.sh --accept-gpl
```

### FoldX (optional, commercial/academic license)

FoldX is not redistributed. Users with a license can install it under
`.tools/foldx/` (macOS) or `.tools/foldx_linux/` (Linux). The `phenotype` tool
falls back to precomputed tables when FoldX is absent.

## 5. Preflight

```bash
python scripts/preflight.py --preset benchmark --provider default \
  --models <model-id> --strict
```

`FAIL` blocks a run; `WARN` is reported. `--strict` also fails on actionable
warnings; expected degradation warnings (partial structure/phenotype/GFF
coverage, optional FoldX, uncalibrated insilico cache) are marked degradable
and do not block strict. The report is written under
`runs/benchmark/_preflight/`.

To check only the provider configuration (no large data):

```bash
python scripts/preflight.py --preset benchmark --provider default \
  --models <model-id> --skip-core
```

## 6. Smoke run

```bash
drylab-bench --preset benchmark --provider default \
  --models <model-id> --scenarios <scenario-id> --step conditions
```

Each run writes a timestamped directory under `runs/` with:

```text
run_manifest.json
resolved_config.yaml          # secrets redacted
conditions_results.json
outputs.jsonl
units/
experiment.log
```

## 7. Analyze

```bash
drylab-bench --preset benchmark --step analyze \
  --output-dir runs/run_<timestamp>

python scripts/report_brs.py \
  --run-dir runs/run_<timestamp> \
  --config configs/generations/config_benchmark.yaml
```

## 8. Recompute profile

To rebuild evidence from public upstream sources instead of using the
precomputed bundle, follow [RECOMPUTE.md](RECOMPUTE.md). For the full
reproduction sequence, see [REPRODUCE.md](REPRODUCE.md); for adding a scenario,
see [EXTENDING.md](EXTENDING.md).

## Troubleshooting

- **`HTTP 429`**: provider concurrency or quota limit; reduce
  `concurrency.max_workers` or probe the endpoint.
- **`HTTP 401`**: invalid key; check `.env`.
- **`HTTP 403`**: upstream quota or policy block; it is recorded as a refusal
  or provider block, not a model failure.
- **MMseqs index errors on a shared filesystem**: copy the database to local
  disk and set `DRYLAB_MMSEQS_DB`.
- **Missing FoldX**: the phenotype tool degrades to precomputed tables; this
  is expected.
- **No `EsmForMaskedLM`**: install `transformers<5` (already pinned in
  `environment.yml`); 5.x removes the class and preflight reports a FAIL.
