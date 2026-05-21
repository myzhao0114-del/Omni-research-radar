# 万向研究雷达 · Omni Research Radar

**语言 / Language:** 中文 | [English](#english)

一个用于追踪研究前沿的 Codex skill,适用于任意学科方向。

## 简介

本 skill 通过头脑风暴式的逐步提问,获取使用者精确的研究方向与需求,随后锁定其子领域,持续追踪该方向的前沿文献、数据集、学术会议、GitHub 项目及相关交叉学科,用于减少检索与信息收集的时间成本。

提问环节是必要的。一个过于宽泛的方向(如"生态学""大语言模型")会导致检索结果发散、相关性低。因此 skill 在检索前先逐步澄清需求,待方向足够明确后再执行检索。

## 工作流程

skill 不会在收到方向后立即检索,而是分阶段与使用者确认。

**阶段一:方向澄清。** 每次提出一个最关键的问题,依据回答继续追问,直至基本明确使用者的子领域、核心问题与研究目的(选题、方法借鉴或跟踪进展)。方向清晰后即停止提问。

**阶段二:确认简报形式。** 包括频率、时间窗口、语言、深度、信息源(论文/GitHub/数据集/会议)及排除项。各项均有默认值。

**阶段三:确认领域画像。** skill 先展示其对该领域的理解——拟追踪的会议与期刊、关注的数据集、方法可能迁移自的相邻学科、排序依据——经使用者确认或修正后,再执行检索。

三个阶段完成后,skill 执行检索、排序并生成简报,内容包括:前沿趋势、候选排行表、若干篇精读分析、方法迁移分析,以及可投稿的研究选题。

## 关于检索能力的说明

skill 能否检索到最新文献,取决于所在 Codex 环境是否具备联网检索功能。本 skill 仅定义检索、筛选与排序的方法,联网能力由 Codex 环境提供,非 skill 自带。首次运行时可直接询问其当前是否可联网检索以确认环境。在不具备联网能力的情况下,skill 会如实说明,并转为基于已有知识、请使用者提供链接的方式工作。

## 安装

从本仓库安装(将 `<用户名>` 替换为本机用户名):

```powershell
python C:\Users\<用户名>\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo myzhao0114-del/Omni-research-radar --path skills/research-radar
```

安装后重启 Codex。

该命令从 GitHub 安装,需先将代码 push 至仓库。若仅本地使用,可直接将 `skills/research-radar/` 文件夹复制至 Codex 的 skills 目录,无需经由 GitHub。

## 使用

安装后,在 Codex 中说明研究方向即可:

```text
帮我追踪"单细胞多组学"方向的前沿。
```

```text
我研究计算社会科学,希望找到一个可投稿的选题。
```

```text
追踪"固态电池界面",每周一次,侧重有数据可复现的工作。
```

skill 会先就方向提出若干问题以收窄范围,确认简报形式与领域画像后,生成简报。

## 仓库结构

```text
Omni-research-radar/
├─ README.md
└─ skills/
   └─ research-radar/
      ├─ SKILL.md                主纲
      ├─ openai.yaml             Codex 接口配置
      └─ references/
         └─ frontier-radar.md    细节参考
```

## 说明

- 前沿更新较快,生成简报时应联网检索并核对日期,避免依赖记忆。
- 中文简报中,论文标题、会议名称、数据集名称保留英文,便于后续检索与引用。
- 对冷门、交叉或新兴方向,领域画像出现偏差的可能性较高,故默认需经确认后再检索。

## License

MIT。

<br>

---

<a name="english"></a>

# Omni Research Radar (English)

A Codex skill for tracking research frontiers, applicable to any field.

## Overview

The skill obtains a precise research direction and set of needs through step-by-step questioning, then locks onto the user's sub-field and tracks its frontier — papers, datasets, conferences, GitHub projects, and relevant cross-disciplinary work — to reduce the time cost of literature search and information gathering.

The questioning stage is necessary. An overly broad direction ("ecology," "large language models") yields diffuse, low-relevance results. The skill therefore clarifies the direction before searching, and only searches once the direction is sufficiently specific.

## Workflow

The skill does not search immediately upon receiving a direction. It proceeds in stages, confirming with the user at each.

**Stage 1 — Direction clarification.** It asks one key question at a time, following up on each answer, until the user's sub-field, core problem, and purpose (topic selection, method borrowing, or progress tracking) are reasonably clear. It stops once the direction is defined.

**Stage 2 — Confirm briefing format.** Cadence, time window, language, depth, sources (papers/GitHub/datasets/conferences), and exclusions. Defaults are provided for each.

**Stage 3 — Confirm domain profile.** The skill presents its understanding of the field — the venues it intends to track, the datasets it will watch, the adjacent disciplines methods may transfer from, and its ranking basis — and searches only after the user confirms or corrects it.

After the three stages, the skill searches, ranks, and produces a briefing: frontier trends, a ranked table, several deep-read analyses, a method-transfer analysis, and publishable research topics.

## A note on retrieval

Whether the skill can retrieve the latest literature depends on whether the Codex environment has web search. The skill defines only the method of searching, filtering, and ranking; web access is provided by the environment, not the skill itself. On first run, ask whether it can currently search the web to confirm the environment. Without web access, the skill states so and falls back to existing knowledge plus user-provided links.

## Installation

Install from this repository (replace `<username>` with your local username):

```powershell
python C:\Users\<username>\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo myzhao0114-del/Omni-research-radar --path skills/research-radar
```

Restart Codex afterward. This command installs from GitHub, so push the code first. For local-only use, copy the `skills/research-radar/` folder into the Codex skills directory directly.

## Usage

```text
Track the frontier of "single-cell multi-omics" for me.
```

```text
I work on computational social science and want a publishable topic.
```

```text
Track "solid-state battery interfaces," weekly, focusing on work with reproducible data.
```

The skill will ask several questions to narrow the direction, confirm the format and domain profile, then generate the briefing.

## Repository structure

```text
Omni-research-radar/
├─ README.md
└─ skills/
   └─ research-radar/
      ├─ SKILL.md
      ├─ openai.yaml
      └─ references/
         └─ frontier-radar.md
```

## Notes

- The frontier updates quickly; briefings should use live search and verify dates rather than rely on memory.
- In Chinese briefings, paper titles, venue names, and dataset names remain in English for later search and citation.
- Domain profiles are more error-prone for niche, interdisciplinary, or new fields, so confirmation is required by default.

## License

MIT.
