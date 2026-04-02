# Evaluation Protocol — Three-Layer Assessment

## Overview

The evaluation system has three layers that work together to produce a trustworthy score:

```
Layer 1: Role Board      → Weighted score (0-100)
Layer 2: Devil's Advocate → Severity alarm (1-10)  
Layer 3: Blind Jury       → Majority vote (new vs old)
```

---

## Layer 1: Role Board Evaluation

### Execution

For each board member (in parallel when possible via sub-agents):

1. Load the member's role card from `board/members/member-*.md`
2. Load the current design documents from `design/**/*.md`
3. Load the project profile from `design/project-profile.md` (for blocker context)
4. Each member scores independently — **no communication between members**
5. Extract SCORE from each member's output
6. Calculate weighted average using weights from `board/board-config.md`

### Score Calculation

```
weighted_score = sum(member_score * member_weight for all members)

Example:
CEO(8.0)*0.15 + CFO(6.5)*0.15 + CTO(7.0)*0.12 + User(7.5)*0.15 
+ Partner(6.0)*0.12 + Gov(8.0)*0.10 + Public(7.0)*0.08 + Investor(7.5)*0.13
= 1.20 + 0.975 + 0.84 + 1.125 + 0.72 + 0.80 + 0.56 + 0.975
= 7.195 → normalize to 71.95/100
```

### Collecting Qualitative Data

Beyond the score, collect from each member:
- REASON (for the iteration log)
- WEAKNESS (to guide next iteration)
- BLOCKER_RESPONSE (to track blocker resolution progress)

---

## Layer 2: Devil's Advocate

### Purpose

The devil's advocate is not a scorer — it's an attacker. Its job is to find what the role board might miss due to their dimension-specific tunnel vision.

### Execution

After the role board scores are in:

1. Load `board/devil-advocate.md`
2. Provide: current design docs + role board scores + role board weaknesses
3. The devil's advocate sees what the board said and looks for what they missed

### Devil's Advocate Prompt

```markdown
# Devil's Advocate

## Mission
Your job is NOT to score. Your job is to ATTACK the design and find its most 
fatal flaw — the thing the role board might have collectively missed.

## Attack Vectors
1. LOGICAL CONSISTENCY — Does the design contradict itself anywhere?
2. HIDDEN ASSUMPTIONS — What unverified assumptions does this design rest on?
   What happens if they're wrong?
3. SYSTEMIC RISK — Is there a single point of failure that kills everything?
4. EXECUTABILITY — The design looks good on paper, but can this team actually 
   build it with their stated resources and timeline?
5. COUNTERFACTUAL — If the most optimistic assumption fails, does the design 
   still work?
6. GAMING DETECTION — Is the design document "saying the right things" vs 
   "solving real problems"? Look for buzzword density, vague promises, 
   missing specifics.

## You receive
- The current design documents
- The project profile (including stated blockers)
- The role board's scores and weaknesses

## Your job
Find what they missed. Be ruthless but fair.

## Output Format (strict)
FATAL_FLAW: <the most dangerous problem, one sentence>
HIDDEN_ASSUMPTION: <the riskiest unverified assumption>
COMMITTEE_BLIND_SPOT: <what the role board collectively ignored>
GAMING_ALERT: <"none" if genuine, or describe the gaming behavior detected>
SEVERITY: <1-10, where 10 = fatal, do not proceed>
RECOMMENDATION: <one sentence of what should change>
```

### Severity Thresholds

| Severity | Meaning | Action |
|----------|---------|--------|
| 1-3 | Minor concerns | Informational, no impact on loop |
| 4-5 | Notable issues | Logged as priority for next iteration |
| 6-7 | Serious concerns | Flagged in report, influences ideation |
| 8-8.4 | Critical | `warning` status even if score improved |
| 8.5-10 | Fatal | **PAUSE loop, request human review** |

### Consecutive Severity Auto-Pause

即使单轮 severity 未达到 8.5，连续高严重度也表明设计存在结构性问题：

| Condition | Action |
|-----------|--------|
| 连续 3 轮 severity ≥ 7 | **PAUSE** — 结构性问题，请求用户指导 |
| 连续 2 轮 severity ≥ 8 | **PAUSE** — 反复高危，不应继续盲目迭代 |
| Severity 趋势连续 5 轮上升 | **WARNING** — 在报告中标记为 `escalating_risk` |

检查 consecutive severity 时读取 results.tsv 最后 N 行的 `devil_sev` 列。

---

## Layer 3: Blind Jury

### Purpose

Prevents score inflation. The jury sees two versions of the design without knowing which is new and which is old. If they prefer the old version, the change is rejected regardless of board score improvement.

### Trigger Conditions

The blind jury does NOT run every iteration (too expensive). It triggers when:

1. **Periodic**: Every 3 iterations
2. **Dispute**: Board score changed by less than ±1.0 (ambiguous improvement)
3. **Suspicious**: Score improved significantly BUT devil's advocate severity also increased (possible gaming)
4. **Manual**: User requests it via `/autoboard:report`

### Execution Protocol

```
Step 1: Prepare two versions
├── Version X: design docs BEFORE this iteration's change
└── Version Y: design docs AFTER this iteration's change
├── Randomly assign X/Y labels (new version could be either X or Y)
└── Strip all timestamps, commit hashes, iteration numbers

Step 2: Summon 3 anonymous jurors
├── Juror Alpha (cold start, no session history, no context)
├── Juror Beta  (cold start, no session history, no context)  
└── Juror Gamma (cold start, no session history, no context)
Each receives ONLY: project profile + Version X + Version Y

Step 3: Each juror independently answers
├── "Which version is better? X or Y?"
├── "By how much? (significantly / slightly / hard to tell)"
└── "Why? One sentence."

Step 4: Tally votes
├── 3:0 or 2:1 → majority wins
├── If winner is the OLD version → DISCARD (even if board score improved)
├── If "hard to tell" from all 3 → DISCARD (no meaningful improvement)
└── If winner is the NEW version → confirms improvement
```

### Cross-Model Evaluation (Optional)

为增强 Blind Jury 的独立性，可为 Layer 3 使用与 Layer 1/2 不同的模型：

| Configuration | Layer 1 & 2 | Layer 3 (Jury) | Benefit |
|--------------|-------------|----------------|---------|
| Same-model (default) | haiku | haiku | 低成本、一致性 |
| Cross-model | haiku | sonnet | 更强的独立判断 |
| Full-cross | sonnet | opus | 最高质量，高成本 |

在 `board-config.md` 中配置 `jury_model` 字段。未配置时使用默认（与 board 相同模型）。

**为什么 cross-model 有价值**：同一模型在 Layer 1 打分和 Layer 3 比较时可能有系统性偏好一致性，cross-model 打破这种相关性，使 Blind Jury 更接近真正的"盲审"。

### Juror Prompt Template

```markdown
# Blind Review

You are an independent reviewer. You will see two versions of a project design 
(Version X and Version Y). You do NOT know which version came first.

## Project Context
[project-profile.md content]

## Version X
[design docs - one version]

## Version Y  
[design docs - other version]

## Your Task
1. Which version is better overall? X or Y?
2. By how much? (significantly better / slightly better / hard to tell)
3. Why? (one sentence)

## Rules
- Judge on substance, not style
- "Better" means more likely to succeed as a real project
- If both are essentially the same quality, say "hard to tell"

## Output Format (strict)
WINNER: <X or Y>
MARGIN: <significantly / slightly / hard_to_tell>
REASON: <one sentence>
```

---

## Combined Decision Logic

After all three layers complete:

```python
def decide(board_score, prev_score, devil_severity, jury_result, jury_triggered):
    
    # Fatal flaw → pause for human
    if devil_severity >= 8.5:
        return "PAUSE"
    
    # Consecutive high severity → structural problem
    if consecutive_severity_ge_7 >= 3 or consecutive_severity_ge_8 >= 2:
        return "PAUSE"
    
    # Blind jury was triggered
    if jury_triggered:
        if jury_result == "old_wins":
            return "DISCARD"  # Jury says old was better
        elif jury_result == "hard_to_tell":
            return "DISCARD"  # No meaningful improvement
        elif jury_result == "new_wins" and board_score > prev_score:
            return "KEEP"     # Both agree: improvement
        elif jury_result == "new_wins" and board_score <= prev_score:
            return "KEEP"     # Trust jury's unbiased judgment
    
    # No jury, use board score
    else:
        if board_score > prev_score:
            if devil_severity >= 8:
                return "KEEP_WITH_WARNING"
            return "KEEP"
        elif board_score == prev_score:
            # Check if design got simpler (fewer words, cleaner structure)
            if design_is_simpler:
                return "KEEP"
            return "DISCARD"
        else:
            return "DISCARD"
```

### Status Values for results.tsv

| Status | Meaning |
|--------|---------|
| `keep` | Improvement confirmed, commit stays |
| `keep_warning` | Improved but devil flagged serious concern |
| `discard` | No improvement or regression, git revert |
| `jury_override` | Board said improve, jury disagreed → discard |
| `jury_confirm` | Both board and jury agree: improvement |
| `pause` | Fatal flaw detected, waiting for human |
| `crash` | Evaluation failed to run |
| `no_op` | Agent made no actual change |
| `stale` | 5+ consecutive discards, strategy escalation needed |

---

## `design_is_simpler` Judgment Criteria

在决策逻辑中，`design_is_simpler` 用于判断设计是否变得更精简。具体标准：

1. **Word count**: 修改后总字数减少 ≥ 5%（删除冗余内容）
2. **Structure**: 层级结构变浅（嵌套层级减少）或段落数减少
3. **Redundancy**: 消除了跨文档的重复内容
4. **Clarity**: 同等信息量用更少的文字表达（用 `git diff --stat` 辅助判断）

满足以上任意 2 条即可判定为 simpler。注意：删除关键信息不算 simpler，仅删除冗余/重复/过度阐述的内容才算。

---

## Partial Evaluation Mode (Optional)

当迭代仅修改特定模块（如只改了 business-model.md）时，可只调用相关角色评分以节省 token：

| Modified Document | Relevant Roles (minimum) | Always Included |
|------------------|--------------------------|-----------------|
| business-model.md | CFO, CEO, Investor | Devil's Advocate |
| architecture.md | CTO, CEO | Devil's Advocate |
| user-experience.md | User, Public | Devil's Advocate |
| go-to-market.md | CEO, Partner, Investor | Devil's Advocate |
| risk-mitigation.md | CFO, CTO, Gov | Devil's Advocate |
| overview.md | ALL (cross-cutting) | Devil's Advocate |

### Rules
- **overview.md 或多文件修改 → 全量评估**（不使用 partial mode）
- Partial mode 下，未参与的角色沿用上轮分数
- **Blind Jury 不支持 partial mode** — jury 触发时始终做全量比较
- 在 results.tsv 的 description 中标记 `[partial:CFO,CEO,Investor]`
- 用户可在 intake 阶段选择是否启用 partial mode（默认关闭）
