---
name: autoboard
description: "Autonomous project design optimizer — iteratively improves project designs via AI board committee scoring, devil's advocate attacks, and blind jury validation (autoresearch pattern). Trigger on: project optimization, design iteration, board review, stakeholder simulation, 'improve my project/plan/BP', evaluate my idea, BP/PRD review, or iterative multi-angle refinement."
---

# Autoboard — Autonomous Project Design Optimizer

An autoresearch-style iterative loop that replaces `val_bpb` with a multi-layer AI board committee. Instead of optimizing model weights, it optimizes project design documents through simulated stakeholder evaluation.

**Core loop:** Modify design -> Board scores -> Devil attacks -> Blind jury validates -> Keep/Discard -> Repeat

## Commands

| Command | Purpose |
|---------|---------|
| `/autoboard` | Full flow: intake -> board setup -> run loop |
| `/autoboard:intake` | Project diagnosis only — guide user to articulate their project |
| `/autoboard:board` | Configure the evaluation committee |
| `/autoboard:run` | Start the iteration loop (requires intake + board done first) |
| `/autoboard:report` | Show current progress and score trends |
| `/autoboard:pause` | Pause loop and generate interim summary |

## How It Works

### The Problem
Project design has no single metric like `val_bpb`. Quality is multi-dimensional and subjective.

### The Solution
Engineer a **three-layer evaluation pipeline** that outputs a single number:

```
Layer 1: Role Board (8 stakeholder agents score independently)
    -> weighted average score (0-100)
Layer 2: Devil's Advocate (attacks the design's foundations)  
    -> severity score (1-10, acts as safety net)
Layer 3: Blind Jury (3 anonymous jurors compare old vs new, blind to which is which)
    -> majority vote (confirms real improvement vs score inflation)
```

### The Loop (autoresearch pattern)
```
Phase 1: REVIEW   — read design docs + score history + git diff
Phase 2: IDEATE   — pick what to change based on low scores & blockers  
Phase 3: MODIFY   — one atomic change to design docs
Phase 4: COMMIT   — git commit before verification
Phase 5: VERIFY   — run three-layer evaluation
Phase 6: DECIDE   — keep/discard/pause based on evaluation
Phase 7: LOG      — append to results.tsv
Phase 8: REPEAT   — back to Phase 1
```

## Detailed Protocols

Each phase has a detailed reference document. Read the relevant one when entering that phase:

| Phase | Reference | When to read |
|-------|-----------|-------------|
| Intake (project diagnosis) | `references/intake-protocol.md` | When running `/autoboard` or `/autoboard:intake` |
| Board setup (presets & roles) | `references/board-presets.md` | When configuring the committee |
| Board setup (file creation) | `references/board-setup-templates.md` | When creating runtime board files |
| Evaluation & scoring | `references/evaluation-protocol.md` | During Phase 5 (VERIFY) |
| Iteration loop | `references/loop-protocol.md` | When running the loop |

## File Structure (created during setup)

```
<project-root>/
├── .autoboard/
│   ├── program.md              # Agent operating manual
│   ├── board/
│   │   ├── board-config.md     # Committee config (roles + weights)
│   │   ├── members/            # Role cards (one per member)
│   │   ├── devil-advocate.md   # Devil's advocate instructions
│   │   └── blind-jury.md       # Blind jury rules
│   ├── design/                 # Design docs (what the agent modifies)
│   │   ├── project-profile.md  # Project portrait (from intake)
│   │   ├── overview.md
│   │   ├── architecture.md
│   │   ├── business-model.md
│   │   ├── user-experience.md
│   │   ├── go-to-market.md
│   │   └── risk-mitigation.md
│   └── results/
│       └── autoresearch-results.tsv
└── .gitignore                  # Ignore results/
```

**Scope (what the agent modifies):** `.autoboard/design/**/*.md`
**Immutable (the "prepare.py"):** `.autoboard/board/**/*`

## Quick Start

1. 用户说 `/autoboard` → 进入 intake 诊断
2. Intake 完成 → 自动配置评审委员会（默认 8 角色 Balanced 权重）
3. 用户确认迭代轮数 → 开始循环
4. 每轮：修改设计 → 评分 → 决策(keep/discard) → 下一轮
5. 到达轮数上限或用户暂停 → 输出报告

首次使用只需 `/autoboard`，其他命令用于细粒度控制。

## Token Budget & Cost Estimation

每轮迭代的 token 消耗取决于评估层级：

| Layer | Estimated Tokens | Trigger |
|-------|-----------------|---------|
| Layer 1 (Role Board, 8 agents) | ~8K-12K | Every iteration |
| Layer 2 (Devil's Advocate) | ~1.5K-2.5K | Every iteration |
| Layer 3 (Blind Jury, 3 jurors) | ~4K-6K | Every 3 iterations or on dispute |
| Per-iteration overhead (review/modify/log) | ~2K-4K | Every iteration |

**Typical cost per iteration**: ~12K-19K tokens (without jury), ~16K-25K tokens (with jury)

### Budget Control

用户可设置 token 预算上限。在 intake 阶段确认：

```
Budget presets:
- Light (5 rounds):    ~80K tokens
- Standard (10 rounds): ~160K tokens  
- Deep (20 rounds):    ~320K tokens
- Custom: user specifies max token count
```

**Budget enforcement**: 每轮结束后估算已用 tokens，剩余不足 2 轮时提醒用户。超出预算自动暂停并生成报告。

## Key Principles

1. **Intake first** — never start optimizing without understanding the project and its blockers
2. **One question at a time** during intake — don't overwhelm the user
3. **Atomic changes** — each iteration modifies one focused aspect
4. **Blocker tracking** — every iteration checks if it addresses the user's stated blockers
5. **Anti-gaming** — blind jury + devil's advocate prevent score inflation
6. **Human checkpoints** — configurable review intervals (default every 10 rounds)
7. **Git as memory** — every experiment is committed, successful ones stay, failed ones revert
8. **Iteration transparency** — each轮开始时向用户展示"本轮计划改什么、为什么"
9. **Evaluation consistency** — 同一次运行中所有迭代使用相同的评估方法论

## Iteration Count

The user chooses how many rounds to run:
- **5 rounds**: Quick exploration (~80K tokens)
- **10 rounds**: Standard optimization (~160K tokens)
- **20 rounds**: Deep refinement (~320K tokens)
- **50 rounds**: Comprehensive overhaul (~800K tokens)
- **Unlimited**: Runs until manually stopped or 10 consecutive discards

Human review interval is also configurable (default: every 10 rounds).
