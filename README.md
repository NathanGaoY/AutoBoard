# AutoBoard

**Autonomous Project Design Optimizer for Claude Code**

An autoresearch-style iterative loop that optimizes project design documents through a simulated AI board committee. Instead of optimizing `val_bpb`, it optimizes project quality scores through multi-stakeholder evaluation.

```
Modify design -> Board scores -> Devil attacks -> Blind jury validates -> Keep/Discard -> Repeat
```

## How It Works

AutoBoard engineers a **three-layer evaluation pipeline** to produce a trustworthy quality signal:

| Layer | Role | Output |
|-------|------|--------|
| **Role Board** | 8 stakeholder agents score the design independently | Weighted average (0-100) |
| **Devil's Advocate** | Attacks the design's foundations, finds what the board missed | Severity alarm (1-10) |
| **Blind Jury** | 3 anonymous jurors compare old vs new versions (blind to which is which) | Majority vote |

Each iteration makes one atomic change to the design, commits it to git, evaluates through all three layers, and either keeps or reverts. Failed experiments are preserved in git history for learning.

## Quick Start

```bash
# Install the plugin
/plugin marketplace add nathangao/AutoBoard
/plugin install autoboard@nathangao

# Run it
/autoboard
```

That's it. The skill will guide you through:

1. **Intake** — Diagnose your project (conversational or document upload)
2. **Board Setup** — Configure the evaluation committee (presets available)
3. **Iteration Loop** — Automated modify-evaluate-decide cycle
4. **Report** — Score trends, member breakdowns, improvement history

## Commands

| Command | Purpose |
|---------|---------|
| `/autoboard` | Full flow: intake -> board setup -> run loop |
| `/autoboard:intake` | Project diagnosis only |
| `/autoboard:board` | Configure the evaluation committee |
| `/autoboard:run` | Start the iteration loop |
| `/autoboard:report` | Show progress and score trends |
| `/autoboard:pause` | Pause loop and generate interim summary |

## Features

- **8-role stakeholder board** with configurable weights (CEO, CFO, CTO, User, Partner, Gov, Public, Investor)
- **Industry presets** — EdTech, SaaS, Consumer, Healthcare (auto-adjusts roles and weights)
- **Anti-gaming mechanisms** — Blind jury + devil's advocate prevent score inflation
- **Token budget control** — Estimated cost per round, auto-pause on budget exceeded
- **Iteration transparency** — Shows "what I plan to change and why" before each round
- **Partial evaluation mode** — Only invoke relevant roles to save tokens
- **Parallel experiment branches** — Try two directions simultaneously when stuck
- **Regression detection** — Auto-alerts when scores trend downward
- **Git as memory** — Every experiment committed, failed ones reverted, history preserved

## Example Results

From a real run on a student creative studio project (5 iterations):

```
Iter  Score   Delta   Status          Description
0     54.0    —       baseline        initial evaluation
1     66.7    +12.7   keep_warning    business model & pricing
2     73.0    +6.3    keep_warning    go-to-market execution path
3     79.0    +6.0    keep_confirmed  risk & execution plan (jury: 3/3 Y)
4     70.1    -8.9    discard         UX over-engineering (reverted)
5     80.0    +1.0    keep            competitive moat & action items
```

**Result: 54.0 -> 80.0 (+48%)** in 5 iterations, 80% keep rate.

## What It Optimizes

AutoBoard works on any strategic document set:

- Business Plans (BP)
- Product Requirements Documents (PRD)
- Project Proposals
- Go-to-Market Strategies
- Technical Architecture Docs
- Risk Mitigation Plans

The skill generates and maintains structured design documents under `.autoboard/design/`, iterating on them until the target score is reached or the iteration budget is exhausted.

---

## Standing on the Shoulders of Giants

AutoBoard would not exist without the groundbreaking work of several people and projects. We want to give them the recognition they deserve.

### Andrej Karpathy — [`karpathy/autoresearch`](https://github.com/karpathy/autoresearch)

The entire foundation of AutoBoard comes from [Andrej Karpathy](https://x.com/karpathy)'s **autoresearch** project. Karpathy demonstrated a beautifully simple idea: give an AI agent a training setup, let it modify the code, check if `val_bpb` improved, keep or discard, and repeat. The human writes `program.md` (agent instructions), the agent writes the code.

This "modify -> evaluate -> keep/discard -> repeat" loop is the beating heart of AutoBoard. We simply replaced `val_bpb` with a multi-stakeholder board score, and `train.py` with project design documents. The core insight — that AI agents can autonomously iterate toward a measurable objective — is entirely Karpathy's.

> "The agent modifies train.py, trains for 5 minutes, checks if val_bpb improved, keeps or discards, and repeats."  
> — Andrej Karpathy

### David Cortes — [`davebcn87/pi-autoresearch`](https://github.com/davebcn87/pi-autoresearch)

[David Cortes](https://github.com/davebcn87) (Staff Engineer at Shopify) took Karpathy's concept and generalized it beyond ML training. His **pi-autoresearch** project proved that the autoresearch loop works for *any* optimization target — test speed, bundle size, build times, Lighthouse scores, you name it. This generalization was the conceptual bridge that made AutoBoard possible: if the loop works for any metric, why not project quality?

### Kyle Boddy / Driveline Research — [`drivelineresearch/autoresearch-claude-code`](https://github.com/drivelineresearch/autoresearch-claude-code)

[Kyle Boddy](https://github.com/kyleboddy) and the Driveline Research team ported the autoresearch pattern to **Claude Code** as a pure skill — no MCP server, just instructions the agent follows with its built-in tools. Their **autoresearch-claude-code** project proved that Claude Code's agent capabilities are powerful enough to run autonomous experiment loops. AutoBoard builds directly on this foundation, extending the pattern from code optimization to project design optimization.

### The Lineage

```
karpathy/autoresearch (ML training optimization)
    |
    v
davebcn87/pi-autoresearch (generalized to any metric)
    |
    v
drivelineresearch/autoresearch-claude-code (ported to Claude Code)
    |
    v
nathangao/AutoBoard (applied to project design via AI board committee)
```

### What AutoBoard Adds

While the core loop pattern is inherited, AutoBoard's contribution is the **evaluation function design** for a domain that has no single metric:

- **Three-layer evaluation pipeline** replacing a single `val_bpb` with Role Board + Devil's Advocate + Blind Jury
- **Multi-stakeholder scoring** using 8 weighted agent roles
- **Anti-gaming mechanisms** (blind jury, devil's advocate) to prevent score inflation — a problem unique to subjective evaluation
- **Industry-specific presets** for different project domains
- **Project design as the optimization target** rather than code

We are grateful to stand on such strong foundations.

---

## License

[MIT](LICENSE) — Use it however you want.

## Contributing

Issues and PRs welcome. If you create an industry preset for a new domain, please consider contributing it back.
