<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-blueviolet?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEyczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMFMxNy41MiAyIDEyIDJ6bTAgMThjLTQuNDIgMC04LTMuNTgtOC04czMuNTgtOCA4LTggOCAzLjU4IDggOC0zLjU4IDgtOCA4eiIvPjwvc3ZnPg==" alt="Claude Code Plugin"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Pattern-Autoresearch-orange?style=for-the-badge" alt="Autoresearch Pattern"/>
  <img src="https://img.shields.io/badge/Language-Bilingual_中英-blue?style=for-the-badge" alt="Bilingual"/>
</p>

<h1 align="center">AutoBoard</h1>

<p align="center">
  <b>Autonomous Project Design Optimizer for Claude Code</b><br/>
  <b>面向 Claude Code 的自主项目设计优化器</b>
</p>

<p align="center">
  <a href="#-english">English</a> | <a href="#-中文">中文</a>
</p>

---

# 🇺🇸 English

## What is AutoBoard?

AutoBoard is an **autonomous AI agent loop** that iteratively improves project design documents — business plans, PRDs, go-to-market strategies, and more — through a simulated **multi-stakeholder board committee**.

Instead of Karpathy's `val_bpb` (a single training metric), AutoBoard engineers a **three-layer governance pipeline** to evaluate subjective project quality and produce a trustworthy score.

```
📝 Modify design → 👥 Board scores → 😈 Devil attacks → ⚖️ Jury validates → ✅/❌ Keep/Discard → 🔁 Repeat
```

## Quick Start

```bash
# Install
/plugin marketplace add NathanGaoY/AutoBoard
/plugin install autoboard@NathanGaoY

# Run
/autoboard
```

## 🏛️ Governance Architecture

AutoBoard's core innovation is its **three-layer evaluation pipeline** — designed to solve the fundamental problem that project quality has no single objective metric.

### The Problem

| Domain | Metric | Objective? |
|--------|--------|------------|
| ML Training | `val_bpb` | ✅ Single number, lower is better |
| Code Quality | Test pass rate | ✅ Binary pass/fail |
| **Project Design** | **???** | ❌ Multi-dimensional, subjective |

### The Solution: Three-Layer Governance

```mermaid
graph TD
    subgraph "Layer 1: Role Board 👥"
        CEO["🏢 CEO<br/>Vision & Strategy"]
        CFO["💰 CFO<br/>Financial Viability"]
        CTO["⚙️ CTO<br/>Technical Feasibility"]
        USER["👤 User Rep<br/>Pain Point & UX"]
        PARTNER["🤝 Partner Rep<br/>Collaboration Value"]
        GOV["🏛️ Gov/Regulatory<br/>Compliance & Policy"]
        PUBLIC["📢 Public Opinion<br/>Social Impact & ESG"]
        INVESTOR["📈 Investor<br/>Market & Growth"]
    end

    CEO --> WA["Weighted Average<br/>0-100 Score"]
    CFO --> WA
    CTO --> WA
    USER --> WA
    PARTNER --> WA
    GOV --> WA
    PUBLIC --> WA
    INVESTOR --> WA

    subgraph "Layer 2: Devil's Advocate 😈"
        DEVIL["🔍 Attacks the design<br/>Finds what the board missed"]
    end

    WA --> DEVIL
    DEVIL --> SEV["Severity 1-10"]

    subgraph "Layer 3: Blind Jury ⚖️"
        J1["Juror α"]
        J2["Juror β"]
        J3["Juror γ"]
    end

    SEV --> J1
    SEV --> J2
    SEV --> J3
    J1 --> VOTE["Majority Vote<br/>New vs Old"]
    J2 --> VOTE
    J3 --> VOTE

    VOTE --> DECISION{"✅ Keep<br/>or<br/>❌ Discard"}

    style CEO fill:#4A90D9,color:#fff
    style CFO fill:#50C878,color:#fff
    style CTO fill:#FF6B6B,color:#fff
    style USER fill:#FFD700,color:#000
    style PARTNER fill:#9B59B6,color:#fff
    style GOV fill:#E67E22,color:#fff
    style PUBLIC fill:#1ABC9C,color:#fff
    style INVESTOR fill:#3498DB,color:#fff
    style DEVIL fill:#E74C3C,color:#fff
    style DECISION fill:#2C3E50,color:#fff
```

### Layer 1: Role Board — Multi-Stakeholder Scoring

Eight independent AI agents, each embodying a different stakeholder perspective. They score without seeing each other's results.

| Role | Weight | What They Evaluate |
|------|--------|--------------------|
| 🏢 **CEO** | 15% | Vision clarity, execution strategy, competitive moat, team-market fit |
| 💰 **CFO** | 15% | Revenue model, cost structure, ROI, financial sustainability |
| ⚙️ **CTO** | 12% | Architecture soundness, technical risk, scalability, security |
| 👤 **User** | 15% | Pain point resolution, UX quality, willingness to pay, switching cost |
| 🤝 **Partner** | 12% | Partner motivation, value distribution, trust, exit risk |
| 🏛️ **Gov** | 10% | Regulatory compliance, industry access, policy alignment, sensitivity |
| 📢 **Public** | 8% | Social value, brand risk, ESG alignment, ethical boundaries |
| 📈 **Investor** | 13% | Market ceiling, growth curve, capital efficiency, narrative power |

**Why 8 roles?** Each role has deliberate blind spots. The CEO doesn't think about compliance. The CFO doesn't feel user pain. The CTO doesn't care about narrative. Together, they form a comprehensive evaluation surface with minimal gaps.

### Layer 2: Devil's Advocate — Adversarial Attack

The devil's advocate sees everything the board said, then looks for what they **collectively missed**.

```
🔍 Attack Vectors:
├── Logical Consistency    — Does the design contradict itself?
├── Hidden Assumptions     — What unverified beliefs does it rest on?
├── Systemic Risk          — Single points of failure?
├── Executability          — Looks good on paper, but can they build it?
├── Counterfactual         — What if the most optimistic assumption fails?
└── Gaming Detection       — Is it "saying the right things" vs "solving real problems"?
```

**Severity Scale:**

| Severity | Action |
|----------|--------|
| 1-3 | ℹ️ Informational |
| 4-5 | 📋 Logged as priority |
| 6-7 | ⚠️ Flagged in report |
| 8-8.4 | 🚨 Warning status |
| 8.5-10 | 🛑 **PAUSE — human review required** |

**Auto-pause triggers:**
- 3 consecutive rounds with severity ≥ 7
- 2 consecutive rounds with severity ≥ 8
- 5-round rising severity trend

### Layer 3: Blind Jury — Anti-Gaming Safeguard

Three anonymous jurors compare two versions of the design **without knowing which is new and which is old**.

```mermaid
graph LR
    subgraph "Preparation"
        OLD["📄 Old Design"] --> SHUFFLE{"🔀 Random<br/>X/Y Assignment"}
        NEW["📄 New Design"] --> SHUFFLE
    end

    SHUFFLE --> VX["Version X"]
    SHUFFLE --> VY["Version Y"]

    subgraph "Blind Review (no context, no history)"
        VX --> JA["Juror α: X or Y?"]
        VY --> JA
        VX --> JB["Juror β: X or Y?"]
        VY --> JB
        VX --> JC["Juror γ: X or Y?"]
        VY --> JC
    end

    JA --> TALLY["🗳️ Majority Vote"]
    JB --> TALLY
    JC --> TALLY

    TALLY --> |"New wins"| KEEP["✅ Confirmed"]
    TALLY --> |"Old wins"| REJECT["❌ Discard<br/>(even if board score improved)"]
    TALLY --> |"Hard to tell ×3"| REJECT

    style SHUFFLE fill:#F39C12,color:#fff
    style TALLY fill:#2C3E50,color:#fff
    style KEEP fill:#27AE60,color:#fff
    style REJECT fill:#E74C3C,color:#fff
```

**Why blind?** Without blindness, jurors are biased toward the "new" version (novelty bias). Random X/Y labeling eliminates this. If all three jurors say "hard to tell," the change is discarded — no meaningful improvement was made.

**Trigger conditions** (not every round — too expensive):
- Every 3 iterations (periodic)
- Score changed by < ±1.0 (ambiguous)
- Score up BUT devil severity also up (suspicious)
- Manual request

### Combined Decision Logic

```mermaid
flowchart TD
    START["Evaluation Complete"] --> D1{"Devil severity<br/>≥ 8.5?"}
    D1 -->|Yes| PAUSE["🛑 PAUSE"]
    D1 -->|No| D2{"Consecutive<br/>high severity?"}
    D2 -->|Yes| PAUSE
    D2 -->|No| D3{"Jury<br/>triggered?"}
    D3 -->|Yes| D4{"Jury result?"}
    D3 -->|No| D5{"Score<br/>improved?"}

    D4 -->|"Old wins"| DISCARD["❌ DISCARD"]
    D4 -->|"Hard to tell"| DISCARD
    D4 -->|"New wins"| KEEP["✅ KEEP"]

    D5 -->|Yes| D6{"Devil severity<br/>≥ 8?"}
    D5 -->|"Same"| D7{"Design<br/>simpler?"}
    D5 -->|No| DISCARD

    D6 -->|Yes| WARN["⚠️ KEEP WITH WARNING"]
    D6 -->|No| KEEP

    D7 -->|Yes| KEEP
    D7 -->|No| DISCARD

    style PAUSE fill:#E74C3C,color:#fff
    style DISCARD fill:#E67E22,color:#fff
    style KEEP fill:#27AE60,color:#fff
    style WARN fill:#F1C40F,color:#000
```

## 🔄 The Iteration Loop

```mermaid
graph LR
    R["📖 REVIEW<br/>Read docs +<br/>score history"] --> T["💡 TRANSPARENCY<br/>Show plan<br/>to user"]
    T --> I["🧠 IDEATE<br/>Pick what<br/>to change"]
    I --> M["✏️ MODIFY<br/>One atomic<br/>change"]
    M --> C["📦 COMMIT<br/>Git commit<br/>before verify"]
    C --> V["🔬 VERIFY<br/>Three-layer<br/>evaluation"]
    V --> D["⚖️ DECIDE<br/>Keep or<br/>discard"]
    D --> L["📝 LOG<br/>Append to<br/>results.tsv"]
    L --> R

    style R fill:#3498DB,color:#fff
    style T fill:#9B59B6,color:#fff
    style I fill:#E67E22,color:#fff
    style M fill:#27AE60,color:#fff
    style C fill:#2C3E50,color:#fff
    style V fill:#E74C3C,color:#fff
    style D fill:#F1C40F,color:#000
    style L fill:#1ABC9C,color:#fff
```

Each iteration:
1. **REVIEW** — Read all design docs, score history, git diff, pattern analysis
2. **TRANSPARENCY** — Show user: "I plan to change X because Y" (intervention window)
3. **IDEATE** — Pick the highest-impact change based on low scores & blockers
4. **MODIFY** — One focused, atomic change to design docs
5. **COMMIT** — Git commit before evaluation (so failed experiments can be reverted)
6. **VERIFY** — Run three-layer evaluation pipeline
7. **DECIDE** — Keep/discard/pause based on combined decision logic
8. **LOG** — Append results, back to step 1

## 🎯 Key Advantages

### vs. Human Review

| Dimension | Human Review | AutoBoard |
|-----------|-------------|-----------|
| Perspectives | 1-3 people, same biases | 8 independent roles, structured blind spots |
| Speed | Days to schedule | Minutes per iteration |
| Consistency | Mood-dependent | Same rubric every round |
| Adversarial testing | Rare, awkward to ask | Built-in devil's advocate |
| Bias protection | None | Blind jury prevents gaming |
| History | Lost in meetings | Every experiment in git |

### vs. Single-Agent Feedback

| Dimension | "Ask Claude to review" | AutoBoard |
|-----------|----------------------|-----------|
| Evaluation quality | One perspective, agreeable | 8 roles + adversarial + blind jury |
| Gaming resistance | Easy to manipulate | Three-layer anti-gaming |
| Iteration | Manual, ad-hoc | Autonomous loop |
| Tracking | No history | Full score history + regression detection |
| Methodology | Different every time | Consistent evaluation framework |

### vs. Traditional Consulting

| Dimension | McKinsey / BCG | AutoBoard |
|-----------|---------------|-----------|
| Cost | $$$$$$ | Token cost only (~$1-5 per run) |
| Speed | Weeks | Hours |
| Iteration count | 2-3 rounds | 5-50 rounds |
| Availability | Business hours | 24/7 |
| Objectivity | Client-pleasing bias | Score-driven, anti-gaming |

## 🏭 Industry Presets

AutoBoard auto-detects your project domain and recommends optimized role configurations:

| Preset | Role Changes | Weight Focus |
|--------|-------------|--------------|
| 🎓 **EdTech** | +School Admin, +Parent Rep | Student: 20%, School: 15% |
| 💻 **SaaS** | +Industry Analyst, +Customer Success | User: 15%, CTO: 15% |
| 🛍️ **Consumer** | +Brand Strategist, +Channel Expert | User: 25%, Brand: 12% |
| 🏥 **Healthcare** | +Patient Advocate | Gov: 18% (heavy regulation) |
| ⚖️ **Custom** | You define | You define |

## 📊 Real-World Results

From an actual 5-iteration run optimizing a student creative studio project:

```
📈 Score Progression:

100 ┤
 90 ┤
 80 ┤                              ●────●  80.0
 70 ┤              ●────●    ✗    /
 60 ┤        ●    /         70.1
 50 ┤  ●    /          (discarded & reverted)
 40 ┤  54.0
    └────┬────┬────┬────┬────┬────
         0    1    2    3    4    5

Iter  Score   Delta    Status          What Changed
─────────────────────────────────────────────────────
  0   54.0    —        baseline        Initial evaluation
  1   66.7    +12.7    ⚠️ keep         Business model & pricing
  2   73.0    +6.3     ⚠️ keep         Go-to-market execution path
  3   79.0    +6.0     ✅ jury 3/3     Risk & execution plan
  4   70.1    -8.9     ❌ discard      UX over-engineering
  5   80.0    +1.0     ✅ keep         Competitive moat & actions

Result: 54.0 → 80.0 (+48%) | 4/5 kept (80%) | 1 correctly discarded
```

**Key learning:** Iteration 4 tried heavy gamification (points, levels, challenges) — the devil's advocate called it "a beautiful empty city" (精美空城). The system correctly discarded it and reverted. Defensive improvements (risk mitigation) scored better than offensive feature additions.

## 🔧 Commands

| Command | Purpose |
|---------|---------|
| `/autoboard` | Full flow: intake → board setup → run loop |
| `/autoboard:intake` | Project diagnosis only |
| `/autoboard:board` | Configure the evaluation committee |
| `/autoboard:run` | Start the iteration loop |
| `/autoboard:report` | Show progress and score trends |
| `/autoboard:pause` | Pause loop and generate interim summary |

## 📋 What It Optimizes

AutoBoard works on any strategic document:

- 📄 Business Plans (BP)
- 📐 Product Requirements Documents (PRD)
- 🗺️ Go-to-Market Strategies
- 🏗️ Technical Architecture Docs
- 🛡️ Risk Mitigation Plans
- 📊 Project Proposals

## 💰 Token Budget

| Round Count | Estimated Tokens | Cost (~) |
|-------------|-----------------|----------|
| 5 rounds | ~80K | ~$0.50 |
| 10 rounds | ~160K | ~$1.00 |
| 20 rounds | ~320K | ~$2.00 |
| 50 rounds | ~800K | ~$5.00 |

Auto-pauses when budget is nearly exhausted. Partial evaluation mode available to reduce cost.

---

# 🇨🇳 中文

## AutoBoard 是什么？

AutoBoard 是一个**自主 AI Agent 循环系统**，通过模拟**多利益方董事会**的方式，自动迭代改进项目设计文档 —— 商业计划书、PRD、市场进入策略等。

核心思路来自 Karpathy 的 autoresearch：把 `val_bpb`（单一训练指标）替换为**三层治理管线**，让 AI 能评估「项目设计质量」这种主观的、多维度的东西。

```
📝 修改设计 → 👥 董事会评分 → 😈 魔鬼攻击 → ⚖️ 盲审验证 → ✅/❌ 保留/丢弃 → 🔁 重复
```

## 快速开始

```bash
# 安装插件
/plugin marketplace add NathanGaoY/AutoBoard
/plugin install autoboard@NathanGaoY

# 运行
/autoboard
```

## 🏛️ 治理架构

### 核心问题

| 领域 | 评价指标 | 客观可量化？ |
|------|---------|------------|
| ML 训练 | `val_bpb` | ✅ 单一数字，越低越好 |
| 代码质量 | 测试通过率 | ✅ 通过/不通过 |
| **项目设计** | **???** | ❌ 多维度、主观、无单一指标 |

### 解决方案：三层治理管线

```mermaid
graph TD
    subgraph "第一层：角色董事会 👥"
        CEO["🏢 CEO<br/>愿景与战略"]
        CFO["💰 CFO<br/>财务可行性"]
        CTO["⚙️ CTO<br/>技术可行性"]
        USER["👤 用户代表<br/>痛点与体验"]
        PARTNER["🤝 合作伙伴<br/>合作价值"]
        GOV["🏛️ 政府/监管<br/>合规与政策"]
        PUBLIC["📢 公众舆论<br/>社会影响"]
        INVESTOR["📈 投资人<br/>市场与增长"]
    end

    CEO --> WA["加权平均分<br/>0-100 分"]
    CFO --> WA
    CTO --> WA
    USER --> WA
    PARTNER --> WA
    GOV --> WA
    PUBLIC --> WA
    INVESTOR --> WA

    subgraph "第二层：魔鬼代言人 😈"
        DEVIL["🔍 攻击设计方案<br/>找到董事会集体遗漏的问题"]
    end

    WA --> DEVIL
    DEVIL --> SEV["严重度 1-10"]

    subgraph "第三层：盲审陪审团 ⚖️"
        J1["陪审员 α"]
        J2["陪审员 β"]
        J3["陪审员 γ"]
    end

    SEV --> J1
    SEV --> J2
    SEV --> J3
    J1 --> VOTE["多数投票<br/>新版 vs 旧版"]
    J2 --> VOTE
    J3 --> VOTE

    VOTE --> DECISION{"✅ 保留<br/>或<br/>❌ 丢弃"}

    style CEO fill:#4A90D9,color:#fff
    style CFO fill:#50C878,color:#fff
    style CTO fill:#FF6B6B,color:#fff
    style USER fill:#FFD700,color:#000
    style PARTNER fill:#9B59B6,color:#fff
    style GOV fill:#E67E22,color:#fff
    style PUBLIC fill:#1ABC9C,color:#fff
    style INVESTOR fill:#3498DB,color:#fff
    style DEVIL fill:#E74C3C,color:#fff
    style DECISION fill:#2C3E50,color:#fff
```

### 第一层：角色董事会 — 多利益方独立评分

8 个独立的 AI Agent，各自扮演不同的利益方角色。**互相看不到对方的评分结果**，防止从众效应。

| 角色 | 权重 | 评估维度 |
|------|------|---------|
| 🏢 **CEO** | 15% | 愿景清晰度、执行策略、竞争壁垒、团队匹配度 |
| 💰 **CFO** | 15% | 收入模型、成本结构、投资回报、财务可持续性 |
| ⚙️ **CTO** | 12% | 架构合理性、技术风险、可扩展性、安全合规 |
| 👤 **用户** | 15% | 痛点解决、用户体验、付费意愿、迁移成本 |
| 🤝 **合作方** | 12% | 合作动机、价值分配、信任度、退出风险 |
| 🏛️ **政府** | 10% | 监管合规、行业准入、政策对齐、政治敏感性 |
| 📢 **公众** | 8% | 社会价值、品牌风险、ESG、伦理边界 |
| 📈 **投资人** | 13% | 市场天花板、增长曲线、资本效率、叙事力 |

**为什么是 8 个角色？** 每个角色都有刻意设计的盲点。CEO 不关心合规，CFO 感受不到用户痛苦，CTO 不在乎叙事力。8 个角色合在一起，才能覆盖评估面的所有维度。

### 第二层：魔鬼代言人 — 对抗性攻击

魔鬼看到董事会所有人说了什么，然后专门找他们**集体遗漏**的问题。

```
🔍 攻击向量：
├── 逻辑一致性    — 设计是否自相矛盾？
├── 隐藏假设      — 依赖了哪些未验证的假设？
├── 系统性风险    — 有没有单点故障？
├── 可执行性      — 纸上谈兵 vs 真能落地？
├── 反事实检验    — 如果最乐观的假设失败了，设计还成立吗？
└── 作弊检测      — 是在"说正确的话"还是"解决真正的问题"？
```

**严重度与行动：**

| 严重度 | 行动 |
|--------|------|
| 1-3 | ℹ️ 记录，不影响循环 |
| 4-5 | 📋 列为下轮优先改进项 |
| 6-7 | ⚠️ 标记到报告中 |
| 8-8.4 | 🚨 即使分数提升也标记警告 |
| 8.5-10 | 🛑 **暂停循环，请求人工介入** |

**自动暂停机制：**
- 连续 3 轮严重度 ≥ 7 → 结构性问题
- 连续 2 轮严重度 ≥ 8 → 反复高危
- 严重度连续 5 轮上升 → 恶化趋势

### 第三层：盲审陪审团 — 反作弊保障

3 位匿名陪审员比较两个版本的设计，**不知道哪个是新版哪个是旧版**。

```mermaid
graph LR
    subgraph "准备阶段"
        OLD["📄 旧版设计"] --> SHUFFLE{"🔀 随机分配<br/>X/Y 标签"}
        NEW["📄 新版设计"] --> SHUFFLE
    end

    SHUFFLE --> VX["版本 X"]
    SHUFFLE --> VY["版本 Y"]

    subgraph "盲审（无上下文、无历史）"
        VX --> JA["陪审员 α: 选 X 还是 Y？"]
        VY --> JA
        VX --> JB["陪审员 β: 选 X 还是 Y？"]
        VY --> JB
        VX --> JC["陪审员 γ: 选 X 还是 Y？"]
        VY --> JC
    end

    JA --> TALLY["🗳️ 多数票决"]
    JB --> TALLY
    JC --> TALLY

    TALLY --> |"新版胜出"| KEEP["✅ 确认改进"]
    TALLY --> |"旧版胜出"| REJECT["❌ 丢弃<br/>（即使董事会分数提升了）"]
    TALLY --> |"3人都说难以区分"| REJECT

    style SHUFFLE fill:#F39C12,color:#fff
    style TALLY fill:#2C3E50,color:#fff
    style KEEP fill:#27AE60,color:#fff
    style REJECT fill:#E74C3C,color:#fff
```

**为什么要盲审？** 如果陪审员知道哪个是新版，会倾向于选新版（新奇偏好）。随机 X/Y 标签消除了这种偏差。如果三位陪审员都说"难以区分"，说明改动没有实质性改进 → 丢弃。

### 组合决策逻辑

```mermaid
flowchart TD
    START["评估完成"] --> D1{"魔鬼严重度<br/>≥ 8.5?"}
    D1 -->|是| PAUSE["🛑 暂停"]
    D1 -->|否| D2{"连续高<br/>严重度?"}
    D2 -->|是| PAUSE
    D2 -->|否| D3{"触发了<br/>盲审?"}
    D3 -->|是| D4{"盲审结果?"}
    D3 -->|否| D5{"分数<br/>提升了?"}

    D4 -->|"旧版胜出"| DISCARD["❌ 丢弃"]
    D4 -->|"难以区分"| DISCARD
    D4 -->|"新版胜出"| KEEP["✅ 保留"]

    D5 -->|是| D6{"魔鬼严重度<br/>≥ 8?"}
    D5 -->|"持平"| D7{"设计变<br/>简洁了?"}
    D5 -->|否| DISCARD

    D6 -->|是| WARN["⚠️ 保留但警告"]
    D6 -->|否| KEEP

    D7 -->|是| KEEP
    D7 -->|否| DISCARD

    style PAUSE fill:#E74C3C,color:#fff
    style DISCARD fill:#E67E22,color:#fff
    style KEEP fill:#27AE60,color:#fff
    style WARN fill:#F1C40F,color:#000
```

## 🔄 迭代循环

```mermaid
graph LR
    R["📖 审阅<br/>读设计文档<br/>+历史分数"] --> T["💡 透明化<br/>向用户展示<br/>本轮计划"]
    T --> I["🧠 构思<br/>选择改进<br/>方向"]
    I --> M["✏️ 修改<br/>一个原子性<br/>改动"]
    M --> C["📦 提交<br/>Git commit<br/>先于验证"]
    C --> V["🔬 验证<br/>三层评估<br/>管线"]
    V --> D["⚖️ 决策<br/>保留或<br/>丢弃"]
    D --> L["📝 记录<br/>写入<br/>results.tsv"]
    L --> R

    style R fill:#3498DB,color:#fff
    style T fill:#9B59B6,color:#fff
    style I fill:#E67E22,color:#fff
    style M fill:#27AE60,color:#fff
    style C fill:#2C3E50,color:#fff
    style V fill:#E74C3C,color:#fff
    style D fill:#F1C40F,color:#000
    style L fill:#1ABC9C,color:#fff
```

## 🎯 核心优势

### 对比人工评审

| 维度 | 人工评审 | AutoBoard |
|------|---------|-----------|
| 视角数量 | 1-3 人，相似偏见 | 8 个独立角色，结构化盲点互补 |
| 速度 | 约几天（协调日程） | 每轮几分钟 |
| 一致性 | 取决于心情和状态 | 每轮相同评分标准 |
| 对抗性测试 | 罕见，面子上不好提 | 内建魔鬼代言人 |
| 偏见防护 | 无 | 盲审防止分数膨胀 |
| 历史记录 | 消失在会议纪要里 | 每次实验都在 git 中 |

### 对比单 Agent 反馈

| 维度 | "让 Claude 帮我看看" | AutoBoard |
|------|---------------------|-----------|
| 评估质量 | 单一视角，容易附和 | 8 角色 + 对抗 + 盲审 |
| 防作弊 | 容易操纵 | 三层反作弊 |
| 迭代方式 | 手动，随意 | 自主循环 |
| 追踪能力 | 无历史 | 完整分数历史 + 回归检测 |
| 方法论 | 每次不一样 | 一致的评估框架 |

### 对比传统咨询

| 维度 | 麦肯锡 / BCG | AutoBoard |
|------|-------------|-----------|
| 费用 | 💰💰💰💰💰 | 仅 token 成本（~$1-5/次） |
| 速度 | 数周 | 数小时 |
| 迭代次数 | 2-3 轮 | 5-50 轮 |
| 可用性 | 工作日 | 24/7 |
| 客观性 | 倾向于取悦客户 | 分数驱动，反作弊 |

## 🏭 行业预设

| 预设 | 角色调整 | 权重侧重 |
|------|---------|---------|
| 🎓 **教育科技** | +学校管理层, +家长代表 | 学生: 20%, 学校: 15% |
| 💻 **SaaS** | +行业分析师, +客户成功 | 用户: 15%, CTO: 15% |
| 🛍️ **消费品** | +品牌策略师, +渠道专家 | 用户: 25%, 品牌: 12% |
| 🏥 **医疗健康** | +患者代表 | 政府: 18%（强监管） |

## 📊 实战案例

真实的 5 轮迭代，优化一个学生创作工作室项目：

```
📈 分数走势：

100 ┤
 90 ┤
 80 ┤                              ●────●  80.0
 70 ┤              ●────●    ✗    /
 60 ┤        ●    /         70.1
 50 ┤  ●    /          （已丢弃并回滚）
 40 ┤  54.0
    └────┬────┬────┬────┬────┬────
         0    1    2    3    4    5

轮次  分数   变化    状态            改动内容
─────────────────────────────────────────────────────
  0   54.0    —      基线            初始评估
  1   66.7   +12.7   ⚠️ 保留        商业模式与定价
  2   73.0   +6.3    ⚠️ 保留        市场进入执行路径
  3   79.0   +6.0    ✅ 盲审 3/3    风险与执行计划
  4   70.1   -8.9    ❌ 丢弃        UX 过度工程化
  5   80.0   +1.0    ✅ 保留        竞争壁垒与行动项

结果：54.0 → 80.0（+48%）| 保留率 80% | 1 轮正确丢弃
```

**关键发现：** 第 4 轮尝试添加游戏化（积分、等级、月度挑战）—— 魔鬼代言人称之为"精美空城"。系统正确地丢弃并回滚了这个改动。防御性改进（风险缓解）比进攻性特性添加更容易得分。

## 🔧 命令

| 命令 | 用途 |
|------|------|
| `/autoboard` | 完整流程：诊断 → 配置 → 运行循环 |
| `/autoboard:intake` | 仅项目诊断 |
| `/autoboard:board` | 配置评审委员会 |
| `/autoboard:run` | 启动迭代循环 |
| `/autoboard:report` | 查看进度和分数趋势 |
| `/autoboard:pause` | 暂停循环并生成中期总结 |

## 💰 Token 预算

| 轮数 | 预估 Token | 大约费用 |
|------|-----------|---------|
| 5 轮 | ~80K | ~$0.50 |
| 10 轮 | ~160K | ~$1.00 |
| 20 轮 | ~320K | ~$2.00 |
| 50 轮 | ~800K | ~$5.00 |

预算即将耗尽时自动暂停。可启用部分评估模式节省 token。

---

# 🙏 Standing on the Shoulders of Giants / 站在巨人的肩膀上

AutoBoard would not exist without the groundbreaking work of the following people and projects.

AutoBoard 的诞生离不开以下项目和作者的开创性工作，我们怀着深深的敬意致以感谢。

## Andrej Karpathy — [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch)

The entire foundation of AutoBoard comes from [Andrej Karpathy](https://x.com/karpathy)'s **autoresearch** project. Karpathy demonstrated a beautifully simple yet profound idea: give an AI agent a training setup, let it modify the code, check if `val_bpb` improved, keep or discard, and repeat. The human writes `program.md` (agent instructions), the agent writes the code.

AutoBoard 的全部底层逻辑来自 [Andrej Karpathy](https://x.com/karpathy) 的 **autoresearch** 项目。Karpathy 展示了一个极其简洁却深刻的理念：给 AI Agent 一个训练环境，让它修改代码，检查 `val_bpb` 是否改善，保留或丢弃，然后重复。人类编写 `program.md`（Agent 指令），Agent 编写代码。

> "The agent modifies train.py, trains for 5 minutes, checks if val_bpb improved, keeps or discards, and repeats."
> — Andrej Karpathy

This "modify → evaluate → keep/discard → repeat" loop is the beating heart of AutoBoard. We replaced `val_bpb` with a multi-stakeholder board score, and `train.py` with project design documents. The core insight — that **AI agents can autonomously iterate toward a measurable objective** — is entirely Karpathy's.

这个"修改 → 评估 → 保留/丢弃 → 重复"的循环是 AutoBoard 的核心引擎。我们只是把 `val_bpb` 替换成了多利益方董事会评分，把 `train.py` 替换成了项目设计文档。**AI Agent 可以自主地向可衡量的目标迭代** —— 这个核心洞察完全归功于 Karpathy。

## David Cortes — [`davebcn87/pi-autoresearch`](https://github.com/davebcn87/pi-autoresearch)

[David Cortes](https://github.com/davebcn87) (Staff Engineer at Shopify) took Karpathy's concept and generalized it beyond ML training. His **pi-autoresearch** project proved that the autoresearch loop works for *any* optimization target — test speed, bundle size, build times, Lighthouse scores, you name it.

[David Cortes](https://github.com/davebcn87)（Shopify Staff Engineer）将 Karpathy 的概念从 ML 训练推广到了通用场景。他的 **pi-autoresearch** 项目证明了 autoresearch 循环可以用于*任何*优化目标 —— 测试速度、打包体积、构建时间、Lighthouse 评分，无所不能。

This generalization was the conceptual bridge that made AutoBoard possible: **if the loop works for any metric, why not project quality?**

这个泛化是连接到 AutoBoard 的概念桥梁：**如果循环适用于任何指标，为什么不能用于项目质量？**

## Kyle Boddy / Driveline Research — [`drivelineresearch/autoresearch-claude-code`](https://github.com/drivelineresearch/autoresearch-claude-code)

[Kyle Boddy](https://github.com/kyleboddy) and the Driveline Research team ported the autoresearch pattern to **Claude Code** as a pure skill — no MCP server, no external dependencies, just instructions the agent follows with its built-in tools. Their project proved that Claude Code's agent capabilities are powerful enough to run autonomous experiment loops.

[Kyle Boddy](https://github.com/kyleboddy) 和 Driveline Research 团队将 autoresearch 模式移植到了 **Claude Code** —— 作为一个纯 skill 实现，不需要 MCP 服务器，不需要外部依赖，只需要 Agent 用内置工具执行的指令。他们的项目证明了 Claude Code 的 Agent 能力足以运行自主实验循环。

AutoBoard builds directly on this foundation, extending the pattern from code optimization to project design optimization.

AutoBoard 直接建立在这个基础之上，将模式从代码优化扩展到了项目设计优化。

## The Lineage / 传承链

```mermaid
graph TD
    A["🧠 karpathy/autoresearch<br/><i>ML training optimization</i><br/><i>ML 训练优化</i>"] --> B["🔧 davebcn87/pi-autoresearch<br/><i>Generalized to any metric</i><br/><i>泛化到任意指标</i>"]
    B --> C["💻 drivelineresearch/autoresearch-claude-code<br/><i>Ported to Claude Code</i><br/><i>移植到 Claude Code</i>"]
    C --> D["🏛️ NathanGaoY/AutoBoard<br/><i>Applied to project design<br/>via AI board committee</i><br/><i>通过 AI 董事会应用于项目设计</i>"]

    style A fill:#FF6B6B,color:#fff
    style B fill:#4ECDC4,color:#fff
    style C fill:#45B7D1,color:#fff
    style D fill:#96CEB4,color:#fff
```

## What AutoBoard Adds / AutoBoard 的创新

While the core loop pattern is inherited, AutoBoard's contribution is the **evaluation function design** for a domain that has no single metric:

核心循环模式是继承的，AutoBoard 的贡献在于为**没有单一指标的领域**设计了评估函数：

- 🏛️ **Three-layer evaluation pipeline** replacing `val_bpb` with Role Board + Devil's Advocate + Blind Jury / 三层评估管线，替代单一的 `val_bpb`
- 👥 **Multi-stakeholder scoring** using 8 weighted agent roles / 8 个加权角色的多利益方评分
- 🛡️ **Anti-gaming mechanisms** to prevent score inflation — unique to subjective evaluation / 反作弊机制，防止分数膨胀
- 🏭 **Industry-specific presets** for different project domains / 行业专用预设
- 📄 **Project design as optimization target** rather than code / 以项目设计而非代码作为优化对象

We are grateful to stand on such strong foundations.

我们感恩站在如此坚实的基础之上。

---

## 📜 License

[MIT](LICENSE) — Use it however you want. / 随便用。

## 🤝 Contributing

Issues and PRs welcome. If you create an industry preset for a new domain, please consider contributing it back.

欢迎提 Issue 和 PR。如果你为新行业创建了预设模板，欢迎贡献回来。
