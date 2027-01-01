# sci-peer-review
Codex skill for three-pass manuscript peer review | SCI 论文三轮模拟审稿与分级修改清单

## 使用

将仓库克隆到 Codex 的技能目录。使用默认目录时，在 PowerShell 或 Bash 中运行以下命令。如果已经安装，请先检查现有版本，避免覆盖个人修改。

```sh
git clone https://github.com/N-Weediia/sci-peer-review.git "$HOME/.codex/skills/sci-peer-review"
```

在 Codex 新会话中附上论文，说明目标期刊，例如

> 请用 $sci-peer-review 作为审稿人审阅这篇论文，目标期刊为 IEEE TIM。请给出一份分级审稿报告和按优先级排列的修改清单。

## 审查范围

1. 核对原创性、研究意义与最接近的已有工作。
2. 检查方法、实验设计、统计分析和结论之间的证据关系。
3. 对照目标期刊的范围与投稿要求，评估适配性和表达。

每个问题按 Critical、Major 或 Minor 分级，附上位置、依据、影响、修改建议与验收标准。无法核实的事项单列。未指定期刊时，期刊适配性留待核实。

本技能用于作者投稿前自查。三轮审查与问题分级是本项目的设计。使用前请确认你有权提供稿件，并遵守相关保密要求。

[完整评审规则](SKILL.md) · [Nature 公开编辑标准](https://www.nature.com/nature/for-authors/editorial-criteria-and-processes)
