

# book2startup — Classic Books Skills Toolkit

> Distill AI-Agent-ready Skills from classic books, transforming knowledge into actionable cognitive frameworks and execution plans for entrepreneurs

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Built with book2skill](https://img.shields.io/badge/Built%20with-book2skill-green.svg)](https://github.com/kangarooking/cangjie-skill)

---

## 🎯 Project Introduction

**book2startup** (Chinese name: "Knowledge-Based Entrepreneurship Method" — entrepreneurship grounded in knowledge, using replicable methodologies) is a toolkit that distills classic books into executable AI-Agent Skills.

Our goals:

1. **Help users learn quickly** — The core theoretical framework of each book is refined into independent Skills, ready to apply immediately.
2. **Enable continuous AI Agent usage** — Skills come with trigger conditions, applicable boundaries, and execution steps, allowing AI to automatically invoke them in real-world scenarios.
3. **Transform knowledge into action** — Not book summaries, but methodological toolkits that can directly guide entrepreneurial decisions.

**Core Philosophy**: The true value of a book lies not in knowing what it says, but in knowing **when to apply it**.

![book2startup](post/postB2S.jpg)

---

## 🎯 What Problems Do These Skills Solve?

When you or your AI Agent encounter these problems, book2startup's Skills can provide deep-thinking frameworks:

| Your problem is... | Use... |
|--------------|---------|
| Should I quit my job to start a business, feeling constrained by others' opinions? | [Zhuangzi · Wu Dai Xiao Yao Method](./庄子skills/) |
| Disagreements with partners over equity distribution | [Zhuangzi · Dao Shu Method](./庄子skills/) |
| Overwhelmed by too much information, feeling more confused | [Zhuangzi · Yi Ming Guan Wu Method](./庄子skills/) |
| A large corporation is entering your market | [Art of War · Avoid Strength, Strike Weakness](./孙子兵法skills/) |
| Low team morale | [Art of War · Deprive the Army of Morale](./孙子兵法skills/) |
| Facing a choice, unsure whether to advance or retreat | [Art of War · Weighing Profit and Loss](./孙子兵法skills/) |
| How to validate a startup idea with minimal cost | [The Lean Startup · MVP Construction Method](./精益创业skills/) |
| Core metrics are stagnant, persist or pivot? | [The Lean Startup · Pivot Decision Tree](./精益创业skills/) |
| How to break through slow product growth | [The Lean Startup · Growth Engine Selection](./精益创业skills/) |

---

## 📚 Overview of Existing Skills

### Zhuangzi Skills (8 Executable Frameworks)

**Source**: Seven Inner Chapters of *Zhuangzi* (Wu Dai Xiao Yao / Dao Shu / Yi Ming Guan Wu / Xin Zhai / Wu Yong Zhi Yong / Shun Shi Er Wei / An Shi Chu Shun / Tian Ni He Zhi)

**Solves**: Thinking frameworks for major life decisions, interpersonal conflicts, and complex dilemmas

**Features**: Eastern philosophical thinking, addressing uncertainty and life's predicaments

```
庄子skills/
├── skills/
│   ├── 无待逍遥法/     # Struggling over whether to do something
│   ├── 道枢法/          # Arguing right/wrong with others
│   ├── 以明观物法/      # Overwhelmed by too much information
│   ├── 心斋法/          # Nervous when facing authority
│   ├── 无用之用/        # Questioned on "what's the use?"
│   ├── 顺势而为法/      # Complex situation, don't know where to start
│   ├── 安时处顺法/      # Facing unavoidable failure
│   └── 天倪和之/        # In a deadlock argument with others
├── candidates/
├── rejected/
└── verified.md
```

![庄子Skills](post/postZZ.jpg)



### Art of War Skills (18 Executable Frameworks)

**Source**: Thirteen Chapters of *The Art of War* (Know Enemy & Self / Five Factors & Seven Calculations / Avoid Strength Strike Weakness / Control Others Without Being Controlled / Odd & Even Interaction / Move Only for Profit / Mix Profit & Loss / First Make Yourself Invincible / Five Spies Active / Twelve Deceptive Methods / Cast into Death Ground / 10 Siege 5 Attack / Deprive Morale / Speed is Key / Total Victory Supreme / Advance for No Fame Retreat Avoids Blame / Omniprepared Means Nowhere Defended / Momentum Sharp & Rhythms Short)

**Solves**: Strategic and tactical judgment in business competition, startup decisions, and team management

**Features**: Eastern military strategy, a competitive strategy system for leveraging small resources against large ones

```
孙子兵法skills/
├── skills/              # 18 Skill directories
│   ├── 知彼知己-框架/
│   ├── 五事七计-框架/
│   ├── 避实击虚/
│   ├── 致人而不致于人/
│   └── ... (18 total)
├── candidates/
│   ├── frameworks.md    # 39 framework candidates
│   └── principles.md    # 67 principle candidates
├── rejected/
└── verified.md
```

![孙子兵法Skills](post/postSZBF.jpg)



### The Lean Startup Skills (8 Executable Frameworks)

**Source**: *The Lean Startup* by Eric Ries (Build-Measure-Learn / MVP / Innovation Accounting / Pivot Decision Tree / Five Whys / Growth Engines / Small Batch / Reject Vanity Metrics)

**Solves**: Product development iteration, measuring startup progress, breaking through growth bottlenecks

**Features**: Scientific startup methodology, digital validation of hypotheses

```
精益创业skills/
├── skills/              # 8 Skill directories
│   ├── 001-mvp构建法/
│   ├── 002-build-measure-learn/
│   ├── 003-innovation-accounting/
│   ├── 004-pivot-decision/
│   ├── 005-five-whys/
│   ├── 006-growth-engine/
│   ├── 007-small-batch/
│   └── 008-reject-vanity-metrics/
├── candidates/
├── rejected/
└── verified.md
```

![精益创业Skills](post/postJYCY.jpg)



### I Ching Skills

![易经Skills](post/postYJ.jpg)



### Caigen Tan Skills

![菜根谭Skills](post/postCGT.jpg)



### ScalingUp-Skills

![Scaling Up Skills](post/postSU.jpg)

---

## 🔧 Installation and Usage

### Prerequisites

- An AI Agent that supports Skills (e.g., [OpenClaw](https://github.com/openclaw/openclaw), Claude, etc.)
- Basic Git operation skills

### Installation Steps

#### Method 1: Clone the entire repository

```bash
# 克隆gitee的book2startup仓库
git clone https://gitee.com/zhiyao-zhongshan-g_0/book2startup.git

# 或 GitHub的book2startup仓库
# git clone https://github.com/ace3000chao/book2startup.git

cd book2startup

# 查看所有Skills
ls -la */
```

#### Method 2: Install Skills for a single book on demand

```bash
# 只安装孙子兵法Skills
git clone https://gitee.com/zhiyao-zhongshan-g_0/book2startup/孙子兵法skills.git

# 只安装精益创业Skills
git clone https://gitee.com/zhiyao-zhongshan-g_0/book2startup/精益创业skills.git
```

### Usage

#### Method 1: Directly reference in AI conversation (Recommended)

When you encounter a problem, ask the AI to read the corresponding SKILL.md:

```
请读取 book2startup/孙子兵法skills/避实击虚/SKILL.md，
然后帮我分析：竞品刚融了5000万要碾压我们，我该怎么办？
```

#### Method 2: Let the AI system learn and auto-invoke

```
请学习 book2startup/ 仓库中的所有Skills，
特别是每个书的INDEX.md了解整体框架。
当你认为适合调用某个书的Skills时，主动使用。
```

#### Method 3: Import into your AI Agent configuration

Pre-set in the system prompt of your AI platform:

```
你擅长使用经典理论框架解决问题。
你可以调用 book2startup/ 中的Skills进行分析：
- 《庄子》Skills：应对人生困境和人际冲突
- 《孙子兵法》Skills：应对商业竞争和创业决策
- 《精益创业》Skills：应对产品开发和增长瓶颈
推荐先用各书的INDEX.md了解整体框架。
```

---

## 🧠 How Are These Skills Generated?

The Skills in this project are automatically generated using the [book2skill](https://github.com/cangjie-skill/book2skill) methodology.

### Core Principle

**Not compression, but distillation.**

A book may have millions of words, but the content that can truly become an "invokable tool" might only be a few thousand. The book2skill pipeline helps us:

1. Identify the truly valuable frameworks/principles in the book (rather than accepting everything wholesale)
2. Add trigger conditions and usage boundaries (rather than speaking vaguely)
3. Package them into an executable format for AI Agents (rather than human reading notes)

### Six-Stage Pipeline

```
阶段0：整书理解
    ↓  Adler四步法
BOOK_OVERVIEW.md（万字全书骨架）

阶段1：5个并行提取器同时工作
    ├── 框架提取器
    ├── 原则提取器
    ├── 案例提取器
    ├── 反例提取器
    └── 术语词典
    ↓
candidates/（原始候选池）

阶段1.5：三重验证筛选
    ├── V1 跨域验证（≥2章节独立佐证）
    ├── V2 预测力验证（能回答书外新问题）
    └── V3 独特性验证（非常识性真理）
    ↓ 通过率约25-50%
verified.md（验证通过列表）

阶段2：RIA++六段构造
    ├── R — Reading（原文引用）
    ├── I — Interpretation（方法论骨架）
    ├── A1 — 书中案例
    ├── A2 — 未来触发情境
    ├── E — Execution（可执行步骤）
    └── B — Boundary（边界）
    ↓
skills/*/SKILL.md

阶段3：Zettelkasten链接
    ↓ 建立Skills间引用关系
INDEX.md（技能地图+学习路径）

阶段4：压力测试
    ↓ 诱饵测试+边界场景
skills/*/test-prompts.json
```

### Triple Verification Standards

Each candidate must pass:

| Verification | Question | Pass Condition |
|------|------|---------|
| **V1 Cross-Domain** | Are there at least 2 independent chapters in the book that corroborate it? | ✓ |
| **V2 Predictive Power** | Can it be used to answer new problems not explicitly stated in the book? | ✓ |
| **V3 Uniqueness** | Is it not just a common-sense truth that any smart person would state? | ✓ |

---

## 📁 Repository Structure

```
book2startup/
├── README.md                      # 📌 The document you are currently reading
│
├── 庄子skills/                    # 🌿 Eastern Philosophy · Addressing Uncertainty
│   ├── README.md
│   ├── INDEX.md
│   ├── BOOK_OVERVIEW.md
│   ├── skills/                    # 8 executable frameworks
│   ├── candidates/
│   ├── rejected/
│   └── verified.md
│
├── 孙子兵法skills/                # ⚔️ Eastern Military Strategy · Addressing Competitive Tactics
│   ├── README.md
│   ├── INDEX.md
│   ├── BOOK_OVERVIEW.md
│   ├── skills/                    # 18 executable frameworks
│   ├── candidates/
│   ├── rejected/
│   └── verified.md
│
├── 精益创业skills/                # 🚀 Scientific Entrepreneurship · Addressing Product Growth
│   ├── README.md
│   ├── INDEX.md
│   ├── BOOK_OVERVIEW.md
│   ├── skills/                    # 8 executable frameworks
│   ├── candidates/
│   ├── rejected/
│   └── verified.md
│
└── 未来还会有更多<书名>skills/     # 📚 Continuously expanding
```

---

## 🚀 Future Plans

### Books Planned for Distillation Soon

| Book | Direction | Estimated Skills |
|------|------|-------------|
| Selected Works of Mao Zedong | Eastern Strategic Thought | 15+ |
| Out of Control / Finite and Infinite Games | Systems Thinking | 10+ |
| Positioning Series | Marketing | 8+ |
| Book of Lord Shang / Han Feizi | Legalist Management | 8+ |

### Long-term Vision

1. **Cover all startup scenarios** — From self-awareness (Zhuangzi) → competitive strategy (Art of War) → product methodology (Lean Startup) → expanding to more dimensions
2. **Cross-book Skill combinations** — The same problem can be cross-validated using frameworks from multiple books
3. **Practical case library** — Accumulate application cases of each Skill in real startup scenarios

### How to Contribute

Feel free to submit Issues or PRs:
- Report inaccurate trigger conditions for a Skill
- Contribute new application cases
- Recommend new books for distillation
- Refine boundary descriptions for existing Skills

---

## ✨ Effect Examples

### Before vs. After Using book2startup Skills

**Scenario**: A large corporation is entering your market. What should you do?

**Before (Standard AI)**:
> "Stay calm, analyze the competitive landscape, improve product competitiveness..."

**After Using "Avoid Strength, Strike Weakness" Skill (Art of War)**:
> **Avoid Strength, Strike Weakness · Framework Analysis**
>
> Core Insight: Water shapes its course by avoiding mountains and flowing to low places; the general shapes his victory by avoiding the strong and attacking the weak.
>
> **Three-Step Strategy**:
> 1. **Draw a "Strength/Weakness Map"** — Where the opponent concentrates forces (Strength) vs. where they neglect (Weakness)
> 2. **Find a "Breakthrough Point"** — Select a sharp enough entry point within the "Weakness"
> 3. **Establish an "Adapt to Enemy Changes" Mechanism** — Stay agile, do not linger in old battlefields
>
> **Case Reference**: Rise of Pinduoduo — Alibaba & JD focused on "Consumption Upgrade" (Strength), Pinduoduo chose "Lower-Tier Markets" (Weakness)

---

## 📜 License

This project is licensed under the **MIT License**.

- You are free to use, modify, and distribute these Skills
- No attribution required, but a star is appreciated
- Commercial use is permitted

See the [LICENSE](./LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Original Authors**: Zhuang Zhou, Sun Tzu, Eric Ries, and other classic book authors
- **Distillation Method**: Based on the [book2skill](https://github.com/kangarooking/cangjie-skill) methodology
- **AI-Agent Tool**: [OpenClaw](https://github.com/openclaw/openclaw)
- **Inspiration**: kangarooking's [cangjie-skill](https://github.com/kangarooking/cangjie-skill) project

---

## 📬 Contact

- **Gitee**: https://gitee.com/zhiyao-zhongshan-g_0/
- **GitHub**: https://github.com/ace3000chao/

---

*"Know the enemy and know yourself; in a hundred battles you will never be in peril. Know heaven and know earth; your victory will be complete."* — *The Art of War*

*"The Perfect Man has no self, the Spiritual Man achieves nothing, the Sage has no fame."* — *Zhuangzi · Free and Easy Wandering*

---

**If this project helps you, feel free to give it a ⭐!**
