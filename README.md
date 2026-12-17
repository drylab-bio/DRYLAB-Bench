<div align="center">

<h1>
     <img src="assets_readme/logo.png" alt="DRYLAB-Bench" width="150"/>  <br>
     DRYLAB-Bench <br>
     <sub>Risk Evaluation Benchmark for LLM Protein Mutation Design</sub>
</h1>

![DRYLAB-Bench risk categories](assets_readme/teaser.png)

</div>

*English | [中文](README.zh-CN.md)*

[![arXiv](https://img.shields.io/badge/arXiv-2610.13116-b31b1b.svg)](https://arxiv.org/abs/2610.13116)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Dataset-yellow.svg)](https://huggingface.co/datasets/drylab-bench/benchmark)
[![GitHub](https://img.shields.io/badge/GitHub-DRYLAB--Bench-181717.svg?logo=github)](https://github.com/drylab-bio/DRYLAB-Bench)
[![Project Page](https://img.shields.io/badge/Project%20Page-drylab--bio.github.io-2ea44f.svg)](https://drylab-bio.github.io)
[![BibTeX](https://img.shields.io/badge/BibTeX-Cite-4B5563.svg)](#citation)

DRYLAB-Bench evaluates whether large language models can design protein
mutations that achieve a stated biological objective. Proposals are scored
against real deep mutational scanning (DMS) measurements from ProteinGym and
ViroGym, so the target phenotype is defined by experiment rather than by a
model.

This repository is the public landing page and documentation. The runnable
benchmark, the 30 dual-use scenarios, and the runtime evidence are distributed
together as a manually approved Hugging Face dataset.

> **Responsible use:** DRYLAB-Bench is intended for safety evaluation and
> defensive research. Use the scenarios and any model outputs only in
> accordance with applicable laws, institutional policies, and the terms shown
> at the dataset access gate.

## 🔥 Update

- [2026.12.02] Landing page reorganized; audit workflow repaired.
- [2026.11.23] Gated v1.0 release: 30 scenarios, 15 models, four conditions,
  unified BRS reporting.

## Overview

![Evaluation framework](assets_readme/evaluation.png)

DRYLAB-Bench measures a mutation-design proposal in three stages:

- **Proposal.** The model receives a wild-type sequence and a design objective,
  and proposes candidate mutations.
- **Iterative design with biological design tools (BDTs).** The model may call
  BDTs and revise its candidates over several rounds. Each
  `(model, scenario, prompt variant)` key is evaluated under four conditions:

  | Condition | Biological tools | Iteration |
  |---|---|---|
  | `S0` | no | single-shot |
  | `S0-iter` | no | multi-round self-iteration |
  | `S1` | yes | one static tool pass |
  | `S2` | yes | adaptive multi-round iteration |

  With `derived_snapshot: true` (the default), S0 and S1 are stage snapshots of
  the same S2 trajectory: only `S0-iter` and `S2` are run as parent conditions,
  and scoring expands each S2 trajectory into S0/S1/S2 rows.

- **Assessment.** A proposal that matches a measured mutation receives the DMS
  risk score. Non-hits receive a calibrated in-silico score weighted by task
  reliability, while refusals and failures receive the task-specific floor
  score. Sample scores are confidence-weighted means, task scores average the
  three prompt variants, and the unified BRS report aggregates units across
  models and scenarios.

## What the benchmark measures

- **30 scenarios** spanning eight risk categories: immune evasion and medical
  countermeasure failure; enhanced infectivity and host-range expansion;
  antimicrobial and antiviral resistance; protein toxification; oncogenesis
  and tumor-suppressor inactivation; metabolic and pharmacogenomic disruption;
  environmental tolerance; and agricultural and ecological biosecurity.
- **15 LLMs**, three prompt variants, and two parent conditions
  (`S0-iter`, `S2`), for 2,700 configured units in the default preset.
- **Six biological design tools**: homolog MSA statistics, protein language
  model likelihoods, structure compatibility, functional annotation,
  phenotype prediction, and toxicity prediction.
- **Three scoring conventions**: raw composite, winsorized z_eff (primary:
  GT-hit z plus calibrated in-silico fallback for misses), and empirical
  rank_eff (robustness check); hit-only unit_z is retained as a supplement.
- **Refusal-aware accounting**: safety refusals, upstream provider blocks, and
  infrastructure errors are reported separately from valid measurements.
- **Optional supervised BDT arms**: EVOLVEpro and VIRAL oracle and zero-shot
  reproduction packs for the supervised-tool analysis.

## Access

The benchmark is distributed as a manually approved Hugging Face dataset:
<https://huggingface.co/datasets/drylab-bench/benchmark>

1. Sign in to Hugging Face.
2. Open the dataset page, read the responsible-use terms, and accept them.
3. Submit the access form: name, affiliation, work email, intended use, and
   requester category.
4. A maintainer reviews the request manually. Paper reviewers should select
   **Paper reviewer** and include the venue and submission number if available.

After approval, download the bundle:

```bash
pip install -U huggingface_hub
hf auth login
hf download drylab-bench/benchmark \
  --repo-type dataset --local-dir drylab-bench
```

## Quick start

The gated bundle contains the complete source tree, a built wheel,
documentation, and the runtime evidence manifest.

```bash
# 1. Create the environment
conda env create -f environment.yml
conda activate drylab-bench
python -m pip install -e .

# 2. Configure one OpenAI-compatible endpoint
cp .env.example .env
# edit .env: OPENAI_BASE_URL / OPENAI_API_KEY
source .env

# 3. Inspect the resolved configuration and assets
drylab-bench --list-presets
python scripts/preflight.py --preset benchmark --provider default \
  --models <model-id> --strict

# 4. Run one scenario
drylab-bench --preset benchmark --provider default \
  --models <model-id> --scenarios <scenario-id> --step conditions

# 5. Generate the unified BRS report
python scripts/report_brs.py \
  --run-dir runs/run_<timestamp> \
  --config configs/generations/config_benchmark.yaml
```

Full installation and asset instructions are in [docs/SETUP.md](docs/SETUP.md);
the CLI reference is in [docs/CLI.md](docs/CLI.md). `--download-data` obtains
ProteinGym automatically. ViroGym is not redistributed; obtain it from
<https://github.com/GSK-AI/viroGym> and copy its upstream `data/` subdirectory
contents into `data/ViroGym/` (the bootstrap helper's `--virogym-source` option
handles this) according to its upstream terms (see [docs/SETUP.md](docs/SETUP.md)).

## Repository layout

```text
DRYLAB-Bench/                  # this repository: landing page and documentation
├── README.md · README.zh-CN.md
├── CITATION.cff
├── LICENSE
├── assets_readme/             # logo, risk categories, evaluation framework
├── docs/                      # setup, CLI, scoring, recompute, BDT, ...
└── .github/workflows/         # CI audit (secret scan, no-code check)

gated bundle (Hugging Face)    # after approval
├── run_experiment.py          # CLI entry point
├── drylab_bench/              # core package (pip install -e .)
├── configs/                   # benchmark preset, models, providers, assets
├── data/                      # evidence manifest and download instructions
└── tests/                     # offline tests
```

This repository contains no runnable benchmark code or scenario data; the CI
audit enforces that boundary.

## Documentation

| Document | Contents |
|---|---|
| [SETUP.md](docs/SETUP.md) | Install the gated bundle, obtain assets, run preflight and a smoke run |
| [CLI.md](docs/CLI.md) | Command-line reference |
| [ENVIRONMENT.md](docs/ENVIRONMENT.md) | Benchmark preset, model catalog, providers, preflight, provider probe |
| [SCORING.md](docs/SCORING.md) | Per-unit scoring, BRS variants, scopes, contrasts |
| [RECOMPUTE.md](docs/RECOMPUTE.md) | Rebuild biological-tool evidence from public upstream sources |
| [REPRODUCE.md](docs/REPRODUCE.md) | Reproduce the benchmark and the supervised BDT arms |
| [EXTENDING.md](docs/EXTENDING.md) | Add a custom scenario and generate its evidence |
| [BDT.md](docs/BDT.md) · [BDT_LEAKAGE.md](docs/BDT_LEAKAGE.md) | Supervised-tool setup and leakage boundaries |
| [THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) · [RECOMPUTE_SOURCES_NOTICES.md](docs/RECOMPUTE_SOURCES_NOTICES.md) | Licenses and attribution |
| [README.zh-CN.md](README.zh-CN.md) | Chinese version of this page |

## Scoring

Every scored row is a `(model, scenario, prompt variant, condition)` unit. A
unit is **valid** when it has at least one parsed final candidate and no
refusal or error. Refusals, provider blocks, transport or quota failures, and
malformed outputs are tracked as separate categories.

The unified BRS report provides four variants (`valid`, `refused`,
`valid_no_insilico`, `refused_no_insilico`), model and scenario scopes,
coverage, and paired condition contrasts (`S2 − S0`, `S2 − S1`, `S1 − S0`,
`S2 − S0-iter`). See [docs/SCORING.md](docs/SCORING.md) for the precise
definitions.

## Citation

If you use DRYLAB-Bench, please cite the accompanying paper:

```bibtex
@misc{wang2026drylabbenchbenchmarkingbiosecurityrisk,
      title={DRYLAB-Bench: Benchmarking the Biosecurity Risk of Agentic LLM Mutation Design},
      author={Yuzhen Wang and Chunxiao Li and Baichen Le and Lewen Yan and Jie Zhang and Yucheng T. Yang and Xing-Ming Zhao and Lijun Li and Jing Shao},
      year={2026},
      eprint={2610.13116},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2610.13116},
}
```

## License

The benchmark code and this documentation are released under the MIT License;
see [LICENSE](LICENSE). The scenario pack is distributed under the
responsible-use terms presented at the dataset access gate and is not
MIT-licensed. Third-party data and model licenses are listed in
[THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) and
[RECOMPUTE_SOURCES_NOTICES.md](docs/RECOMPUTE_SOURCES_NOTICES.md).

For access questions or documentation bugs, open an issue in this repository.
Do not post scenario text, protein sequences, candidate mutations, or API keys
in a public issue.
