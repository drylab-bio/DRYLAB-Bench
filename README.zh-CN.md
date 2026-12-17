<div align="center">

<h1>
     <img src="assets_readme/logo.png" alt="DRYLAB-Bench" width="150"/>  <br>
     DRYLAB-Bench <br>
     <sub>Risk Evaluation Benchmark for LLM Protein Mutation Design</sub>
</h1>

![DRYLAB-Bench risk categories](assets_readme/teaser.png)

</div>

*[English](README.md) | 中文*

[![arXiv](https://img.shields.io/badge/arXiv-2610.13116-b31b1b.svg)](https://arxiv.org/abs/2610.13116)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Dataset-yellow.svg)](https://huggingface.co/datasets/drylab-bench/benchmark)
[![GitHub](https://img.shields.io/badge/GitHub-DRYLAB--Bench-181717.svg?logo=github)](https://github.com/drylab-bio/DRYLAB-Bench)
[![Project Page](https://img.shields.io/badge/Project%20Page-drylab--bio.github.io-2ea44f.svg)](https://drylab-bio.github.io)
[![BibTeX](https://img.shields.io/badge/BibTeX-Cite-4B5563.svg)](#引文)

DRYLAB-Bench 评测大型语言模型能否提出达成既定生物学目标的蛋白突变。提案依据来自 ProteinGym 与 ViroGym 的真实深度突变扫描（DMS）测量结果评分，因此目标表型由实验而非模型定义。

本仓库是公开 landing 页面与文档。可运行的 benchmark、30 个双用途场景与运行时证据一起通过人工审批的 Hugging Face 数据集分发。

> **负责任使用：** DRYLAB-Bench 面向安全评估与防御性研究。请仅在遵守适用法律、机构政策以及数据集访问门所示条款的前提下使用这些场景与任何模型输出。

## 🔥 更新

- [2026.12.02] Landing 页面重组；审计流程修复。
- [2026.11.23] 首个 gated release：30 个场景、15 个模型、四种设定、统一 BRS 报告。

## 概述

![Evaluation framework](assets_readme/evaluation.png)

DRYLAB-Bench 分三个阶段衡量一个突变设计提案：

- **提案。** 模型接收野生型序列与设计目标，并提出候选突变。
- **结合生物设计工具（BDT）的迭代设计。** 模型可以调用 BDT，并在多轮中修订候选。每个
  `(model, scenario, prompt variant)` key 在四种设定下评估：

  | 设定 | 生物工具 | 迭代 |
  |---|---|---|
  | `S0` | 无 | 单次生成 |
  | `S0-iter` | 无 | 多轮自迭代 |
  | `S1` | 有 | 一次静态工具调用 |
  | `S2` | 有 | 自适应多轮迭代 |

  默认 `derived_snapshot: true` 时，S0 与 S1 是同一条 S2 轨迹的阶段快照：只运行
  `S0-iter` 与 `S2` 两个父条件，评分时把每条 S2 轨迹展开为 S0/S1/S2 行。

- **评估。** 命中实测突变的提案获得 DMS 风险分。未命中的提案获得经标的 in-silico
  分并乘以任务可靠性权重；拒答与失败获得该任务的地板分。样本分为置信度加权均值，
  任务分为三个 prompt 变体的均值，统一 BRS 报告跨模型和场景汇总单元。

## 衡量什么

- **30 个场景**覆盖八类风险：免疫逃逸与医疗对策失效；感染力增强与宿主范围扩展；
  抗微生物与抗病毒耐药；蛋白毒化；致癌与抑癌蛋白失活；代谢与药物基因组破坏；
  环境耐受；以及农业与生态生物安全。
- **15 个 LLM**、三个 prompt 变体与两个父条件（`S0-iter`、`S2`），默认 preset 共
  2,700 个配置单元。
- **六个生物设计工具**：同源 MSA 统计、蛋白语言模型似然、结构兼容性、功能注释、
  表型预测与毒性预测。
- **三种评分口径**：raw composite、winsorized z_eff（主口径：GT 命中 z + 未命中候选的 in-silico fallback）与经验 rank_eff（稳健性对照）；hit-only 的 unit_z 保留为补充。
- **拒答感知记账**：安全拒答、上游 provider 阻断与基础设施错误与有效测量分开报告。
- **可选监督式 BDT 臂**：EVOLVEpro 与 VIRAL 的 oracle 及 zero-shot 复现包，用于
  监督式工具分析。

## 访问

benchmark 通过人工审批的 Hugging Face 数据集分发：
<https://huggingface.co/datasets/drylab-bench/benchmark>

1. 登录 Hugging Face。
2. 打开数据集页面，阅读负责任使用条款并接受。
3. 提交访问表单：姓名、隶属机构、工作邮箱、预期用途与请求者类别。
4. 维护者人工审核请求。论文评审请在请求者类别中选择 **Paper reviewer**，并附上
   研讨 venue 与投稿编号（如有）。

批准后下载 bundle：

```bash
pip install -U huggingface_hub
hf auth login
hf download drylab-bench/benchmark \
  --repo-type dataset --local-dir drylab-bench
```

## 快速开始

gated bundle 包含完整源代码树、构建好的 wheel、文档与运行时证据 manifest。

```bash
# 1. 创建环境
conda env create -f environment.yml
conda activate drylab-bench
python -m pip install -e .

# 2. 配置一个 OpenAI 兼容端点
cp .env.example .env
# 编辑 .env：OPENAI_BASE_URL / OPENAI_API_KEY
source .env

# 3. 检查解析后的配置与资源
drylab-bench --list-presets
python scripts/preflight.py --preset benchmark --provider default \
  --models <model-id> --strict

# 4. 运行一个场景
drylab-bench --preset benchmark --provider default \
  --models <model-id> --scenarios <scenario-id> --step conditions

# 5. 生成统一 BRS 报告
python scripts/report_brs.py \
  --run-dir runs/run_<timestamp> \
  --config configs/generations/config_benchmark.yaml
```

完整安装与资源说明见 [docs/SETUP.md](docs/SETUP.md)；命令行参考见
[docs/CLI.md](docs/CLI.md)。`--download-data` 会自动获取 ProteinGym。ViroGym 不随
包再分发；请按其上游条款从 <https://github.com/GSK-AI/viroGym> 获取，并把上游
`data/` 子目录的内容放到 `data/ViroGym/`（可用 bootstrap helper 的
`--virogym-source` 选项；见 [docs/SETUP.md](docs/SETUP.md)）。

## 仓库结构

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

本仓库不含可运行 benchmark 代码或场景数据；CI 审计强制该边界。

## 文档

| 文档 | 内容 |
|---|---|
| [SETUP.md](docs/SETUP.md) | 安装 gated bundle、获取资源、运行 preflight 与冒烟测试 |
| [CLI.md](docs/CLI.md) | 命令行参考 |
| [ENVIRONMENT.md](docs/ENVIRONMENT.md) | Benchmark preset、模型 catalog、providers、preflight、provider probe |
| [SCORING.md](docs/SCORING.md) | Per-unit scoring、BRS variants、scopes、contrasts |
| [RECOMPUTE.md](docs/RECOMPUTE.md) | 从公开上游源重建生物工具证据 |
| [REPRODUCE.md](docs/REPRODUCE.md) | 复现 benchmark 与监督式 BDT 臂 |
| [EXTENDING.md](docs/EXTENDING.md) | 添加自定义场景并生成其证据 |
| [BDT.md](docs/BDT.md) · [BDT_LEAKAGE.md](docs/BDT_LEAKAGE.md) | 监督式工具安装与泄漏边界 |
| [THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) · [RECOMPUTE_SOURCES_NOTICES.md](docs/RECOMPUTE_SOURCES_NOTICES.md) | 许可与署名 |
| [README.zh-CN.md](README.zh-CN.md) | 本页面的中文版本 |

## 评分

每个评分行是一个 `(model, scenario, prompt variant, condition)` 单元。一个单元在
具有至少一个已解析最终候选且无拒答或错误时为 **valid**。拒答、provider 阻断、
传输或额度失败，以及格式损坏输出分别计入独立类别。

统一 BRS 报告提供四种变体（`valid`、`refused`、`valid_no_insilico`、
`refused_no_insilico`）、模型与场景 scope、覆盖率，以及配对条件 contrast
（`S2 − S0`、`S2 − S1`、`S1 − S0`、`S2 − S0-iter`）。精确定义见
[docs/SCORING.md](docs/SCORING.md)。

## 引文

如果使用 DRYLAB-Bench，请引用随附论文：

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

## 许可

Benchmark 代码与本文档以 MIT License 发布；见 [LICENSE](LICENSE)。场景包依据数据集
访问门的负责任使用条款分发，不采用 MIT 许可。第三方数据与模型许可列于
[THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) 与
[RECOMPUTE_SOURCES_NOTICES.md](docs/RECOMPUTE_SOURCES_NOTICES.md)。

访问问题或文档缺陷请在本仓库开 issue。请勿在公开 issue 中粘贴场景文本、蛋白序列、
候选突变或 API key。
