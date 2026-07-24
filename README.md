# mao-analysis · 毛泽东思想方法论分析 Skill

> **中文** ｜ **English**

---

## 简介 · Introduction

**中文**
一套基于毛泽东思想核心方法论（矛盾论、实践论、战略战术、群众路线、实事求是）的结构化分析工具，帮助 AI（或使用者）把复杂、模糊、卡住的问题"看穿、看清、看稳、落稳"。它**不是政治宣传，而是一套辩证思维武器**，适用于找根因、定方向、做取舍、拆任务、判形势。

**English**
A structured analytical toolkit built on the core methodology of Mao Zedong Thought — the theory of contradiction, the theory of practice, strategy/tactics, the mass line, and seeking truth from facts. It helps an AI (or the user) "see through, see clearly, stay steady, and act firmly" on complex, ambiguous, or stuck problems. It is **not political advocacy — it is a dialectical thinking instrument**, useful for root-cause analysis, direction-setting, trade-off decisions, task decomposition, and situation assessment.

**核心文件 · Core files**
- `SKILL.md` — 主流程（触发条件、七步法、裁剪模式、自检清单）
- `references/frameworks.md` — 框架详解、分析话术、输出模板、完整自检清单（按需加载，不塞入主文件）

---

## 功能特性 · Features

- **七步分析法**：预处理 → 调查 → 矛盾 → 实践 → 战略 → 集中 → 群众路线 → 独立自主
- **四档裁剪模式**：快速（≤300字）/ 标准（≤800字）/ 全流程（≤1200字）/ 按需（≤500字），按问题复杂度自由组合
- **双重护栏**：使用边界（`该用 / 不该用`）+ 输出前自检「核心必过 6 条」，防止空喊口号和分析无结论
- **实事求是贯穿**：一切判断以事实为据，尊重事实高于框架
- **零依赖**：纯 Markdown，无代码、无外部调用，任何支持 skill 的客户端即装即用

- **Seven-step method**: preprocessing → investigation → contradiction → practice → strategy → concentration → mass line → independence
- **Four trim modes**: Quick (≤300 words) / Standard (≤800) / Full (≤1200) / On-demand (≤500), freely combined by problem complexity
- **Double guardrails**: usage boundaries (`use / don't-use`) + a "6 must-pass" pre-output checklist, preventing slogan-shouting and conclusion-less analysis
- **Truth-from-facts throughout**: every judgment rests on facts; respect facts above frameworks
- **Zero dependencies**: pure Markdown, no code, no external calls — works out of the box in any skill-aware client

---

## 安装 · Installation

### 方式一：本地文件夹（推荐）· Option A — Local folder (recommended)

把整个 `mao-analysis/` 文件夹放到以下任一位置，重启客户端即可自动识别：

**中文**
- 用户级（所有项目可用）：`~/.workbuddy/skills/mao-analysis/`
- 项目级（随仓库共享）：`<你的仓库>/.workbuddy/skills/mao-analysis/`

**English**
Place the whole `mao-analysis/` folder in either location; restart the client to auto-detect:

- User-level (all projects): `~/.workbuddy/skills/mao-analysis/`
- Project-level (shared with repo): `<your-repo>/.workbuddy/skills/mao-analysis/`

```bash
# 示例 / Example (Linux / macOS)
git clone https://github.com/<your-username>/mao-analysis.git
mkdir -p ~/.workbuddy/skills
cp -r mao-analysis ~/.workbuddy/skills/mao-analysis
```

### 方式二：导入打包 zip · Option B — Import the packaged zip

从 [Releases](../../releases) 下载 `mao-analysis.zip`，在客户端「技能管理 → +导入技能」中选择该文件，自动校验并启用。

Download `mao-analysis.zip` from [Releases](../../releases), then in the client go to **Skills → + Import Skill**, pick the file, and it validates and enables automatically.

---

## 使用 · Usage

**中文**
当对话出现以下意图时自动触发：需要分析复杂/模糊/卡住的问题、找根本原因、定策略方向、做取舍决策、拆解任务、评估方案，或用户明确说"用矛盾分析法""用毛泽东思想分析问题"等。

触发词举例：矛盾分析法、矛盾论、实践论、集中优势兵力、群众路线、实事求是、用毛泽东思想分析、独立自主、辩证分析、战略规划。

**English**
Triggers automatically when the conversation shows these intents: analyzing a complex/ambiguous/stuck problem, finding root causes, setting a strategy, making trade-off decisions, decomposing tasks, or evaluating options — or when the user explicitly says "use contradiction analysis", "analyze with Mao Zedong Thought", etc.

Example trigger words: contradiction analysis, theory of contradiction, theory of practice, concentrate superior forces, mass line, seek truth from facts, analyze with Mao Zedong Thought, independence, dialectical analysis, strategic planning.

### 裁剪模式表 · Trim-mode table

| 模式 Mode | 步骤 Steps | 字数上限 Word limit | 适用场景 Use case |
|------|---------|---------|---------|
| **快速 Quick** | 预处理→调查→矛盾→集中→独立 | ≤300 | 简单问题，快速出结论 |
| **标准 Standard（默认）** | 预处理→调查→矛盾→实践→战略→集中→独立 | ≤800 | 多数个人/非人际问题（战略型默认落此） |
| **全流程 Full** | 标准 + 群众路线 | ≤1200 | 复杂 / 战略性 / 多方人际问题 |
| **按需 On-demand** | 自由挑 2–4 步 | ≤500 | 经验丰富后自由组合 |

> **中文**：无论哪种模式，第⑦步「独立自主」不可省略——不走⑦ = 分析没结论。
> **English**: In every mode, step ⑦ "independence" is mandatory — skipping it means the analysis has no conclusion.

---

## 方法论核心 · Methodology core

1. **预处理 Preprocess** — 区分事实型/感受型/关系型/战略型，感受型必须先做"感受→事实"还原。
2. **调查 Investigation** — 列事实、分事实与猜测、列待核实项、检查预设立场。
3. **矛盾分析 Contradiction** — 列矛盾，用三测试判主次，看主要方面，判性质，找转化条件。
4. **实践论 Practice** — 认识→实践→再认识，小范围试点，按节奏迭代。
5. **战略战术 Strategy** — 战略上藐视、战术上重视，力量对比 + 阶段划分。
6. **集中优势兵力 Concentration** — 主攻占 60%+ 有效时间，其余最低维持。
7. **群众路线 Mass line** — 多方问题走完整群众路线；纯个人简化为"向谁请教"。
8. **独立自主 Independence** — 逼出一句带置信度的可执行独立判断收尾。

**三灵魂 Three living souls**: 实事求是 · 群众路线 · 独立自主
**核心文献 Core texts**: 《实践论》《矛盾论》《反对本本主义》《论持久战》《集中优势兵力，各个歼灭敌人》

---

## 仓库结构 · Repository structure

```
mao-analysis/
├── SKILL.md                  # 主流程文件 / main skill file
├── README.md                 # 本文件 / this file (bilingual)
└── references/
    └── frameworks.md         # 框架详解、话术、模板、完整自检清单
```

---

## 贡献 · Contributing

**中文**：欢迎提 Issue 或 Pull Request。改动请保持「SKILL.md 精简概要 + references/frameworks.md 深度展开」的双文件架构，并确保 `核心必过 6 条` 在两文件中同源同步。

**English**: Issues and Pull Requests are welcome. Please keep the two-file architecture (`SKILL.md` = concise summary, `references/frameworks.md` = deep detail), and keep the "6 must-pass" checklist identical and in sync across both files.

---

## 许可 · License

**中文**：本仓库以 MIT 许可证发布，可自由使用、修改、再分发。完整许可文本见 <https://opensource.org/licenses/MIT>。
**English**: Released under the MIT License. Free to use, modify, and redistribute. Full text: <https://opensource.org/licenses/MIT>.

---

## 声明 · Disclaimer

**中文**：本 skill 为纯思维方法论工具，不含任何政治立场表达，亦不替代法律、医疗、财务等专业判断。请结合具体情境理性使用。

**English**: This skill is a pure thinking-methodology tool. It expresses no political stance and does not replace professional judgment in law, medicine, finance, etc. Use it critically in context.

---

📌 **Version**: v3.8.0 ｜ **Updated**: 2026-07-23
