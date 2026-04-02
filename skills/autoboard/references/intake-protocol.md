# Intake Protocol — Project Diagnosis

The intake phase transforms scattered, implicit project knowledge into a structured, actionable project profile. This is the foundation for everything that follows — garbage in, garbage out.

## Two Input Paths

### Path A: Conversational Diagnosis (no existing docs)

Guide the user through structured questions, **one at a time**. Wait for each answer before asking the next. Adapt follow-up questions based on responses — skip areas the user has already covered well.

#### Stage 1: Project Essence (5-8 questions)

Ask these in order, skipping any the user has already answered:

1. "用一句话告诉我，你在做什么项目？"
2. "为什么要做这个？解决谁的什么问题？"
3. "你的目标用户或客户是谁？尽量具体描述"
4. "跟现有方案/竞品相比，你的核心差异化在哪？"
5. "项目目前在什么阶段？"
   - Offer choices: 纯想法 / 已有原型 / 已上线 / 已有收入 / 已有融资
6. "团队构成是怎样的？几个人，什么背景？"
7. "商业模式是什么？怎么赚钱？"
8. "有没有竞品？你怎么看它们的优劣势？"

#### Stage 2: Blockers & Friction (4-6 questions) — CRITICAL

This stage is the most important. The blockers identified here directly drive the iteration loop's optimization priorities.

1. "项目目前卡在哪里？具体是什么推不动？"
2. "你认为最大的风险或不确定性是什么？"
3. "有没有你试过但失败的方向？为什么没走通？"
4. "如果只能解决一个问题就能让项目大幅推进，你觉得是哪个？"
5. "外部阻力主要来自哪里？" 
   - Prompt if needed: 政策/合作方/市场认知/资金/行业惯性
6. "内部瓶颈在哪里？"
   - Prompt if needed: 团队能力/技术难度/决策犹豫/资源不足

#### Stage 3: Expectations & Constraints (3-4 questions)

1. "你希望这次迭代帮你优化什么？整体方案还是某个特定模块？"
2. "有没有不能改动的约束？"
   - Examples: 已签合同条款、监管红线、技术栈已定、合作方要求
3. "你希望迭代多少轮？"
   - Offer: 5轮(快速探索, ~80K tokens) / 10轮(标准, ~160K tokens) / 20轮(深度, ~320K tokens) / 50轮(全面) / 无限
4. "优化方向偏向什么？"
   - Offer: 投资人视角 / 用户视角 / 技术视角 / 政策合规 / 综合平衡
   - 如果用户的项目属于已有行业预设的领域（EdTech/SaaS/Consumer/Healthcare），推荐对应行业预设
5. "是否启用 Partial Evaluation（仅评估相关角色以节省 token）？"
   - 默认关闭，推荐在 20+ 轮时开启

### Path B: Document Submission (has BP/PRD/etc)

Accept existing project documents:

**Accepted formats:**
- Business Plan (BP)
- Product Requirements Document (PRD)
- Project Proposal
- Pitch Deck content
- Technical Architecture docs
- Any document that explains the project (even chat logs or notes)

**Submission methods:**
- Paste text directly into conversation (推荐，最可靠)
- Provide local file path:
  - `.md` / `.txt` — 直接读取，无兼容性问题
  - `.pdf` — 支持，使用 Read 工具读取（大文件需分页，每次最多 20 页）
  - `.docx` — 需先转换：建议用户导出为 PDF 或粘贴纯文本。Claude Code 无法直接解析 .docx 二进制格式
  - `.pptx` / `.key` — 不支持直接读取，需用户导出为 PDF 或截图
- Provide URL (online doc) — 通过 WebFetch 抓取，需确保 URL 可公开访问

**After reading the document:**
1. Extract key information, generate a project understanding summary
2. Present the summary to the user: "这是我对你项目的理解，对吗？"
3. Flag **missing or vague** sections
4. Ask supplementary questions for gaps (one at a time)
5. **Always ask about blockers** — documents rarely cover these:
   - "文档里没有提到项目目前卡在哪里——能告诉我吗？"
   - "你觉得最大的阻力在哪？"

## Intake Output

Regardless of path, produce a structured **Project Profile** saved to `.autoboard/design/project-profile.md`:

```markdown
# Project Profile

## Project Overview
[One paragraph: what it is, what it does, for whom]

## Core Value Proposition
[What's different, why customers should choose this]

## Target Customer
[Specific customer profile]

## Business Model
[How it makes money, pricing logic]

## Current Stage
[Progress so far, existing traction/results]

## Team
[Composition and capability distribution]

## Competitive Landscape
[Who are competitors, where does this project sit]

## Blockers & Core Friction
### Primary Blocker
[The thing that's stuck right now]

### External Resistance
[Policy/partner/market/funding friction]

### Internal Bottleneck  
[Team/tech/decision friction]

### Failed Approaches
[What's been tried and didn't work, and why]

### User's Identified Breakthrough Point
[If they could solve one thing, what would it be]

## Iteration Constraints
[Immutable constraints, desired focus area, round count, optimization direction]
```

**Present this to the user for confirmation before proceeding.**

## Blocker Special Handling

Blockers aren't just recorded — they shape the entire optimization process:

1. **Initial scoring weight**: Board members pay extra attention to how the design addresses stated blockers
2. **Agent priority**: When the agent doesn't know what to change, it defaults to addressing blockers
3. **Progress tracking**: results.tsv includes `blocker_addressed` column
4. **Periodic review**: Every 10 rounds, auto-check: are the original blockers being effectively addressed?
