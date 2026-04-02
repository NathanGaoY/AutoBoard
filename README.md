<h1 align="center">AutoBoard</h1>

<p align="center">
  <b>Give your project an AI board of directors.</b><br/>
  <b>给你的项目配一个 AI 董事会。</b>
</p>

<p align="center">
  <a href="#english">English</a>&nbsp;&nbsp;|&nbsp;&nbsp;<a href="#中文">中文</a>
</p>

---

<a name="english"></a>

## What AutoBoard Does

You feed it your project documents — business plan, PRD, go-to-market strategy, anything. AutoBoard then **automatically iterates on them to make them better**, using a simulated board of 8 stakeholders who independently score your design, a devil's advocate who attacks it, and a blind jury who validates that improvements are real.

```
Your BP scores 54/100
    → AutoBoard modifies the business model     → 66.7  (+12.7)
    → improves the go-to-market path            → 73.0  (+6.3)
    → strengthens risk mitigation               → 79.0  (+6.0)
    → tries UX gamification, gets rejected      → 70.1  (reverted)
    → adds competitive moat details             → 80.0  (+1.0)

Your BP now scores 80/100. Five rounds. Fully autonomous.
```

It works on anything strategic: business plans, PRDs, project proposals, GTM strategies, architecture docs, risk plans.

### Install & Run

```bash
/plugin marketplace add NathanGaoY/AutoBoard
/plugin install autoboard@NathanGaoY

/autoboard
```

---

## Why Not Just "Ask Claude to Review It"?

Because a single agent has a single perspective, tends to agree with you, and has no mechanism to prevent score inflation. AutoBoard solves this with a **three-layer governance system** — the same separation-of-powers logic that makes real institutions trustworthy.

```mermaid
graph TD
    D["Your Design Documents"] --> L1

    subgraph L1["Layer 1 — Role Board"]
        direction LR
        CEO["CEO\nVision & Strategy\n15%"]
        CFO["CFO\nFinancial Viability\n15%"]
        CTO["CTO\nTechnical Feasibility\n12%"]
        USR["User Rep\nPain & UX\n15%"]
        PTR["Partner Rep\nCollaboration\n12%"]
        GOV["Gov/Regulatory\nCompliance\n10%"]
        PUB["Public Opinion\nSocial Impact\n8%"]
        INV["Investor\nMarket & Growth\n13%"]
    end

    L1 -->|"Weighted Score\n0–100"| L2

    subgraph L2["Layer 2 — Devil's Advocate"]
        DEV["Attacks the design.\nFinds what the board missed.\nSeverity 1–10."]
    end

    L2 -->|"Score + Severity"| L3

    subgraph L3["Layer 3 — Blind Jury"]
        direction LR
        JA["Juror A"] ~~~ JB["Juror B"] ~~~ JC["Juror C"]
    end

    L3 -->|"Majority Vote"| OUT{"Keep or Discard"}

    style L1 fill:#f0f4ff,stroke:#4A90D9
    style L2 fill:#fff0f0,stroke:#E74C3C
    style L3 fill:#f0fff4,stroke:#27AE60
    style OUT fill:#2C3E50,color:#fff
```

### Layer 1: Role Board — 8 Independent Perspectives

Eight AI agents, each playing a different stakeholder. They score **without seeing each other's results** — no groupthink.

| Role | Weight | Evaluates |
|------|--------|-----------|
| **CEO** | 15% | Vision clarity, execution strategy, competitive moat, team fit |
| **CFO** | 15% | Revenue model, cost structure, ROI, cash flow sustainability |
| **CTO** | 12% | Architecture, technical risk, scalability, security |
| **User Rep** | 15% | Pain point, UX, willingness to pay, switching cost |
| **Partner Rep** | 12% | Partner motivation, value sharing, trust, exit risk |
| **Gov/Regulatory** | 10% | Compliance, licensing, policy alignment, sensitivity |
| **Public Opinion** | 8% | Social value, brand risk, ESG, ethics |
| **Investor** | 13% | Market ceiling, growth trajectory, capital efficiency, narrative |

**Why 8?** Each role has deliberate blind spots. CEO ignores compliance. CFO doesn't feel user pain. CTO doesn't care about narrative. Together they cover every angle. Alone, each is incomplete — that's the point.

### Layer 2: Devil's Advocate — Find What Everyone Missed

After the board scores, the devil sees all their feedback and hunts for what they **collectively overlooked**:

```
Attack Vectors
  |-- Logical consistency     Does the design contradict itself?
  |-- Hidden assumptions      What unverified beliefs does it rest on?
  |-- Systemic risk           Any single point of failure?
  |-- Executability           Paper logic vs. real-world buildability?
  |-- Counterfactual          What if the key optimistic assumption fails?
  +-- Gaming detection        Saying the right things vs. solving real problems?
```

| Severity | What happens |
|----------|-------------|
| 1–3 | Noted, no action |
| 4–5 | Queued for next iteration |
| 6–7 | Flagged in report |
| 8–8.4 | Warning, even if score improved |
| 8.5–10 | **Loop pauses. Human review required.** |

Auto-pause also triggers on: 3 consecutive rounds at severity 7+, or 2 consecutive at 8+.

### Layer 3: Blind Jury — Prove It's Actually Better

Three anonymous jurors receive Version X and Version Y. **They don't know which is new.** Labels are randomly assigned.

```mermaid
graph LR
    OLD["Old Design"] --> R{"Randomly\nassign\nX / Y"}
    NEW["New Design"] --> R

    R --> X["Version X"]
    R --> Y["Version Y"]

    X --> A["Juror A\nX or Y?"]
    Y --> A
    X --> B["Juror B\nX or Y?"]
    Y --> B
    X --> C["Juror C\nX or Y?"]
    Y --> C

    A --> V["Majority Vote"]
    B --> V
    C --> V

    V -->|New wins| K["Confirmed"]
    V -->|Old wins| D["Discard\n(even if score went up)"]
    V -->|All say 'hard to tell'| D

    style R fill:#F39C12,color:#fff
    style K fill:#27AE60,color:#fff
    style D fill:#E74C3C,color:#fff
```

**Why blind?** Without random labeling, jurors are biased toward "new" (novelty bias). Blindness breaks this. If all three say "hard to tell" — the change wasn't meaningful. Discard.

Jury triggers: every 3 iterations, on ambiguous score changes (< ±1.0), or when score and severity both rise (suspicious).

### Decision Logic

```mermaid
flowchart TD
    START["Evaluation\nComplete"] --> S1{"Severity\n>= 8.5?"}
    S1 -->|Yes| PAUSE["PAUSE\nHuman review"]
    S1 -->|No| S2{"Consecutive\nhigh severity?"}
    S2 -->|Yes| PAUSE
    S2 -->|No| S3{"Jury\ntriggered?"}

    S3 -->|Yes| S4{"Jury says..."}
    S3 -->|No| S5{"Score\nimproved?"}

    S4 -->|Old wins| DISC["DISCARD"]
    S4 -->|Hard to tell| DISC
    S4 -->|New wins| KEEP["KEEP"]

    S5 -->|Yes| S6{"Severity >= 8?"}
    S5 -->|Same| S7{"Simpler?"}
    S5 -->|No| DISC

    S6 -->|Yes| WARN["KEEP\nwith warning"]
    S6 -->|No| KEEP
    S7 -->|Yes| KEEP
    S7 -->|No| DISC

    style PAUSE fill:#E74C3C,color:#fff
    style DISC fill:#E67E22,color:#fff
    style KEEP fill:#27AE60,color:#fff
    style WARN fill:#F1C40F,color:#000
```

---

## The Loop

Each iteration runs through 8 phases:

```mermaid
graph LR
    A["REVIEW\nRead docs &\nscore history"] --> B["PREVIEW\nShow user\nthe plan"]
    B --> C["IDEATE\nPick highest-\nimpact change"]
    C --> D["MODIFY\nOne atomic\nchange"]
    D --> E["COMMIT\nGit commit\nbefore eval"]
    E --> F["VERIFY\nThree-layer\nevaluation"]
    F --> G["DECIDE\nKeep or\ndiscard"]
    G --> H["LOG\nRecord in\nresults.tsv"]
    H --> A

    style A fill:#3498DB,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#27AE60,color:#fff
    style E fill:#2C3E50,color:#fff
    style F fill:#E74C3C,color:#fff
    style G fill:#F1C40F,color:#000
    style H fill:#1ABC9C,color:#fff
```

1. **REVIEW** — Read all design docs, score history, git diff
2. **PREVIEW** — Tell the user: "I plan to change X because Y" (so they can intervene)
3. **IDEATE** — Pick the change with the highest expected impact
4. **MODIFY** — Make one focused change
5. **COMMIT** — Git commit before evaluation (so failures can be cleanly reverted)
6. **VERIFY** — Run the three-layer pipeline
7. **DECIDE** — Keep / discard / pause
8. **LOG** — Write results, loop back

---

## Advantages

### vs. "Ask Claude to review my plan"

| | Single Agent | AutoBoard |
|-|-------------|-----------|
| Perspectives | 1, agreeable | 8 independent, adversarial |
| Improvement | One-shot feedback | Autonomous iteration loop |
| Anti-gaming | None — easy to steer | Blind jury + devil's advocate |
| History | Lost after the chat | Every experiment in git |
| Methodology | Ad-hoc, inconsistent | Structured, reproducible |

### vs. Human board review

| | Human Review | AutoBoard |
|-|-------------|-----------|
| Perspectives | 1–3 people, correlated biases | 8 roles, structured independence |
| Turnaround | Days to schedule | Minutes per round |
| Consistency | Depends on mood | Same rubric every time |
| Adversarial challenge | Socially awkward to attack | Built-in devil's advocate |
| Cost | Meeting hours + prep | ~$1–5 in tokens |

### vs. Consulting firms

| | McKinsey / BCG | AutoBoard |
|-|---------------|-----------|
| Cost | $150K+ | ~$1–5 per run |
| Iterations | 2–3 rounds | 5–50 rounds |
| Speed | Weeks | Hours |
| Availability | Scoped engagement | On demand, 24/7 |
| Bias | Client-pleasing | Score-driven |

---

## Industry Presets

AutoBoard detects your project domain and recommends a tuned committee:

| Domain | Adjusted Roles | Weight Emphasis |
|--------|---------------|-----------------|
| **EdTech** | + School Admin, + Parent Rep | Student 20%, School 15% |
| **SaaS** | + Industry Analyst, + Customer Success | User 15%, CTO 15% |
| **Consumer** | + Brand Strategist, + Channel Expert | User 25%, Brand 12% |
| **Healthcare** | + Patient Advocate | Gov 18% (regulation-heavy) |
| **Custom** | You define | You define |

---

## Real Results

Actual 5-round run on a student creative studio project:

```
Score
  80 |                         o-------o  80.0
     |                        /
  70 |             o-------o x 70.1
     |            /          (discarded, reverted)
  60 |      o    /
     |     /
  50 | o  /  54.0
     +----+----+----+----+----+---
       0    1    2    3    4    5   Iteration

#   Score   Delta   Status          Change
0   54.0      -     baseline        Initial evaluation
1   66.7   +12.7    keep (warn)     Business model & pricing
2   73.0    +6.3    keep (warn)     Go-to-market path
3   79.0    +6.0    keep (jury 3/3) Risk & execution plan
4   70.1    -8.9    DISCARD         UX over-engineering
5   80.0    +1.0    keep            Competitive moat

54 -> 80 (+48%)  |  4/5 kept  |  1 correctly rejected
```

Iteration 4 added gamification (points, levels, monthly challenges). The devil's advocate called it "a beautiful empty city" (精美空城) — looks impressive, solves nothing. The system discarded and reverted it. This is the anti-gaming system working as designed.

---

## Token Budget

| Rounds | Est. Tokens | ~Cost |
|--------|------------|-------|
| 5 | ~80K | $0.50 |
| 10 | ~160K | $1.00 |
| 20 | ~320K | $2.00 |
| 50 | ~800K | $5.00 |

Auto-pauses when budget runs low. Partial evaluation mode available.

---

## Commands

| Command | What it does |
|---------|-------------|
| `/autoboard` | Full flow: diagnose project, configure board, run loop |
| `/autoboard:intake` | Diagnose project only |
| `/autoboard:board` | Configure the evaluation committee |
| `/autoboard:run` | Start iteration loop |
| `/autoboard:report` | View progress and score trends |
| `/autoboard:pause` | Pause and generate interim report |

---

<a name="中文"></a>

# 中文

## AutoBoard 做什么

你把项目文档交给它 —— 商业计划书、PRD、市场策略、技术架构、风险方案，什么都行。然后 AutoBoard **自动迭代改进这些文档**：8 个利益方角色独立评分，一个魔鬼代言人攻击方案漏洞，一个盲审陪审团验证改进是否真实。

```
你的 BP 初始得分 54/100
    → AutoBoard 改进商业模式       → 66.7  (+12.7)
    → 完善市场进入路径              → 73.0  (+6.3)
    → 强化风险应对方案              → 79.0  (+6.0)
    → 尝试 UX 游戏化，被否决       → 70.1  (回滚)
    → 补充竞争壁垒细节              → 80.0  (+1.0)

你的 BP 现在得分 80/100。五轮。全自动。
```

### 安装和使用

```bash
/plugin marketplace add NathanGaoY/AutoBoard
/plugin install autoboard@NathanGaoY

/autoboard
```

---

## 为什么不直接「让 Claude 帮我看看」？

因为单个 Agent 只有单一视角，倾向于附和你，而且没有机制防止分数虚高。AutoBoard 用**三层治理系统**解决这个问题 —— 和真实制度中的权力分立逻辑一样。

### 第一层：角色董事会 — 8 个独立视角

8 个 AI Agent 各自扮演不同的利益方，**互相看不到对方的评分**，杜绝从众效应。

| 角色 | 权重 | 评估什么 |
|------|------|---------|
| **CEO** | 15% | 愿景清晰度、执行策略、竞争壁垒、团队匹配 |
| **CFO** | 15% | 收入模型、成本结构、投资回报、现金流 |
| **CTO** | 12% | 架构合理性、技术风险、可扩展性、安全 |
| **用户代表** | 15% | 痛点解决、体验质量、付费意愿、迁移成本 |
| **合作方** | 12% | 合作动机、价值分配、信任度、退出风险 |
| **政府/监管** | 10% | 合规性、行业准入、政策对齐、敏感性 |
| **公众舆论** | 8% | 社会价值、品牌风险、ESG、伦理 |
| **投资人** | 13% | 市场天花板、增长曲线、资本效率、叙事力 |

**为什么是 8 个？** 每个角色有刻意设计的盲点。CEO 不关心合规，CFO 感受不到用户痛苦，CTO 不在乎叙事。8 个角色合在一起才完整 —— 单独任何一个都不够，这正是设计意图。

### 第二层：魔鬼代言人 — 找到集体盲区

董事会评完后，魔鬼看到所有人的反馈，然后专门找他们**集体遗漏**的问题：

```
攻击向量
  |-- 逻辑一致性     设计是否自相矛盾？
  |-- 隐藏假设       依赖了哪些未验证的信念？
  |-- 系统性风险     有没有单点故障？
  |-- 可执行性       纸上逻辑 vs 真能落地？
  |-- 反事实检验     如果最乐观的假设失败了呢？
  +-- 作弊检测       在"说正确的话"还是"解决真正的问题"？
```

| 严重度 | 行动 |
|--------|------|
| 1–3 | 记录，不影响循环 |
| 4–5 | 列为下轮优先项 |
| 6–7 | 在报告中标记 |
| 8–8.4 | 即使分数升了也标警告 |
| 8.5–10 | **暂停循环，请求人工介入** |

连续 3 轮 7+ 或连续 2 轮 8+ 也会自动暂停。

### 第三层：盲审陪审团 — 证明改进是真的

3 位匿名陪审员收到版本 X 和版本 Y，**不知道哪个是新版**。标签随机分配。

- 新版胜出 → 确认改进
- 旧版胜出 → 丢弃（即使董事会分数提升了）
- 三人都说"难以区分" → 丢弃（没有实质性改进）

**为什么要盲审？** 不盲审的话，陪审员会倾向于选"新版"（新奇偏好）。随机标签打破这种偏差。

---

## 核心优势

### 对比「让 Claude 帮我看看」

| | 单 Agent | AutoBoard |
|-|---------|-----------|
| 视角 | 1 个，容易附和 | 8 个独立角色 + 对抗性攻击 |
| 改进方式 | 一次性反馈 | 自主迭代循环 |
| 防作弊 | 无 | 盲审 + 魔鬼代言人 |
| 历史 | 聊完就没了 | 每次实验都在 git 中 |
| 方法论 | 每次不同 | 结构化、可复现 |

### 对比人工评审

| | 人工评审 | AutoBoard |
|-|---------|-----------|
| 视角 | 1–3 人，偏见相似 | 8 角色，结构化独立 |
| 周期 | 约几天（协调日程） | 每轮几分钟 |
| 一致性 | 取决于心情 | 每轮相同标准 |
| 对抗性挑战 | 社交上不好开口 | 内建魔鬼代言人 |
| 成本 | 会议时间 + 准备 | ~$1–5 token 成本 |

### 对比咨询公司

| | 麦肯锡 / BCG | AutoBoard |
|-|-------------|-----------|
| 费用 | ¥100 万+ | ~$1–5 / 次 |
| 迭代 | 2–3 轮 | 5–50 轮 |
| 速度 | 数周 | 数小时 |
| 可用性 | 项目制 | 随时，24/7 |
| 偏见 | 倾向于取悦客户 | 分数驱动 |

---

## 行业预设

| 领域 | 角色调整 | 权重侧重 |
|------|---------|---------|
| **教育科技** | +学校管理层, +家长代表 | 学生 20%, 学校 15% |
| **SaaS** | +行业分析师, +客户成功 | 用户 15%, CTO 15% |
| **消费品** | +品牌策略师, +渠道专家 | 用户 25%, 品牌 12% |
| **医疗健康** | +患者代表 | 政府 18%（强监管） |
| **自定义** | 你来定 | 你来定 |

---

## 实战案例

真实 5 轮迭代，优化一个学生创作工作室项目：

```
分数
  80 |                         o-------o  80.0
     |                        /
  70 |             o-------o x 70.1
     |            /          (已丢弃，回滚)
  60 |      o    /
     |     /
  50 | o  /  54.0
     +----+----+----+----+----+---
       0    1    2    3    4    5   轮次

#   分数   变化    状态              改动内容
0   54.0     -     基线              初始评估
1   66.7  +12.7    保留（警告）       商业模式与定价
2   73.0   +6.3    保留（警告）       市场进入路径
3   79.0   +6.0    保留（盲审 3/3）   风险与执行计划
4   70.1   -8.9    丢弃              UX 过度工程化
5   80.0   +1.0    保留              竞争壁垒与行动项

54 → 80 (+48%)  |  4/5 保留  |  1 轮正确否决
```

第 4 轮加了游戏化（积分、等级、月度挑战），魔鬼代言人说这是"精美空城" —— 看起来很好，什么都没解决。系统正确丢弃并回滚。这就是反作弊系统在发挥作用。

---

## Token 预算

| 轮数 | 预估 Token | 大约费用 |
|------|-----------|---------|
| 5 轮 | ~80K | $0.50 |
| 10 轮 | ~160K | $1.00 |
| 20 轮 | ~320K | $2.00 |
| 50 轮 | ~800K | $5.00 |

预算不足时自动暂停。支持部分评估模式节省 token。

---

## 命令

| 命令 | 作用 |
|------|------|
| `/autoboard` | 完整流程：诊断 → 配置 → 运行循环 |
| `/autoboard:intake` | 仅项目诊断 |
| `/autoboard:board` | 配置评审委员会 |
| `/autoboard:run` | 启动迭代循环 |
| `/autoboard:report` | 查看进度和分数趋势 |
| `/autoboard:pause` | 暂停并生成中期报告 |

---

# Standing on the Shoulders of Giants

# 站在巨人的肩膀上

AutoBoard would not exist without the following projects. We want to give them the recognition they deserve.

AutoBoard 的诞生离不开以下项目的开创性工作，我们怀着深深的敬意致以感谢。

---

### Andrej Karpathy — [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch)

The entire foundation. Karpathy demonstrated a beautifully simple idea: let an AI agent modify code, check if a metric (`val_bpb`) improved, keep or discard, repeat. The human writes `program.md`, the agent writes the code.

AutoBoard 的全部底层逻辑。Karpathy 展示了一个极简却深刻的理念：让 AI Agent 修改代码，检查指标（`val_bpb`）是否改善，保留或丢弃，重复。人类写 `program.md`，Agent 写代码。

> *"The agent modifies train.py, trains for 5 minutes, checks if val_bpb improved, keeps or discards, and repeats."*
> — Andrej Karpathy

We replaced `val_bpb` with a board committee score, and `train.py` with design documents. The insight that **AI agents can autonomously iterate toward a measurable objective** is entirely his.

我们把 `val_bpb` 换成了董事会评分，把 `train.py` 换成了设计文档。**AI Agent 可以自主向可衡量目标迭代** —— 这个洞察完全归功于 Karpathy。

---

### David Cortes — [`davebcn87/pi-autoresearch`](https://github.com/davebcn87/pi-autoresearch)

Generalization. [David Cortes](https://github.com/davebcn87) (Staff Engineer, Shopify) proved the autoresearch loop works for *any* optimization target — test speed, bundle size, Lighthouse scores. This was the conceptual bridge: **if the loop works for any metric, why not project quality?**

泛化。[David Cortes](https://github.com/davebcn87)（Shopify Staff Engineer）证明 autoresearch 循环适用于*任何*优化目标。这是概念桥梁：**如果循环适用于任何指标，为什么不能用于项目质量？**

---

### Kyle Boddy / Driveline Research — [`drivelineresearch/autoresearch-claude-code`](https://github.com/drivelineresearch/autoresearch-claude-code)

Claude Code port. [Kyle Boddy](https://github.com/kyleboddy) and team implemented autoresearch as a pure Claude Code skill — no MCP server, no external deps. They proved Claude Code can run autonomous experiment loops. AutoBoard extends their work from code optimization to project design.

Claude Code 移植。[Kyle Boddy](https://github.com/kyleboddy) 团队将 autoresearch 实现为纯 Claude Code skill。他们证明了 Claude Code 能运行自主实验循环。AutoBoard 将其从代码优化扩展到项目设计。

---

### The Lineage / 传承链

```mermaid
graph LR
    A["karpathy/autoresearch\nML training\noptimization"] --> B["davebcn87/pi-autoresearch\nGeneralized to\nany metric"]
    B --> C["drivelineresearch/\nautoresearch-claude-code\nPorted to\nClaude Code"]
    C --> D["NathanGaoY/AutoBoard\nApplied to\nproject design"]

    style A fill:#FF6B6B,color:#fff
    style B fill:#4ECDC4,color:#fff
    style C fill:#45B7D1,color:#fff
    style D fill:#96CEB4,color:#fff
```

### What AutoBoard Adds / AutoBoard 的贡献

The loop is inherited. Our contribution is the **evaluation function** for a domain with no single metric:

循环是继承的。我们的贡献是为**没有单一指标的领域**设计了评估函数：

- **Three-layer governance** — Role Board + Devil's Advocate + Blind Jury replaces `val_bpb`
- **Anti-gaming** — Blind jury + adversarial attack prevent score inflation
- **Multi-stakeholder independence** — 8 weighted roles with deliberate blind spots
- **Industry presets** — Domain-tuned committees
- **Project design as optimization target** — Strategic documents, not code

We are grateful to stand on such strong foundations.

我们感恩站在如此坚实的基础之上。

---

## License

[MIT](LICENSE)

## Contributing

Issues and PRs welcome. If you build a preset for a new industry, please contribute it back.

欢迎提 Issue 和 PR。如果你为新行业创建了预设，欢迎回馈。
