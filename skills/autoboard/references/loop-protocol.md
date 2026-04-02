# Loop Protocol — Iteration Engine

## Prerequisites

Before starting the loop, verify:

1. `.autoboard/design/project-profile.md` exists (intake completed)
2. `.autoboard/board/board-config.md` exists (board configured)
3. `.autoboard/board/members/` has at least 3 member files
4. Git repo is initialized and working tree is clean
5. User has confirmed iteration count and review interval

## Phase 0: Initialization (once)

```bash
# 1. Create results file with headers
echo -e "iter\tcommit\tscore\tdelta\tdevil_sev\tjury\tblocker_addr\tstatus\tdescription\tmember_scores\tweaknesses" \
  > .autoboard/results/autoresearch-results.tsv

# 2. Run baseline evaluation (all three layers)
# Record as iteration 0 with status "baseline"

# 3. Create git branch
git checkout -b autoboard/<project-name>

# 4. Confirm with user and begin
```

## Phase 1: REVIEW (~30 seconds)

Every iteration starts here. Build situational awareness:

1. **Read all design docs**: `design/**/*.md`
2. **Read project profile**: Pay special attention to blockers section
3. **Read recent history**: Last 20 entries from `results/autoresearch-results.tsv`
4. **Read git log**: `git log --oneline -20`
5. **Read last diff**: `git diff HEAD~1` (if last iteration was a keep)
6. **Analyze patterns**:
   - Which members consistently score low? → target those dimensions
   - What's the devil's advocate repeatedly flagging?
   - Are blockers being addressed or ignored?
   - What approaches have been tried and failed?

## Phase 1.5: TRANSPARENCY (iteration preview)

每轮 REVIEW 后、MODIFY 前，向用户展示一行摘要：

```
📋 Iteration #N: 计划修改 [目标文件] — [原因]
   依据: [最低分角色] 得分 X.X，weakness: "[具体弱点]"
```

例如：
```
📋 Iteration #3: 计划修改 risk-mitigation.md — 补充执行风险应对
   依据: CFO 得分 6.0，weakness: "缺乏现金流保护机制"
```

这使用户能实时了解 agent 的决策逻辑，无需等到报告阶段。如果用户看到方向有误可以立即干预。

## Phase 2: IDEATE (strategic)

Based on the review, choose what to change. Priority order:

1. **Fix crashes/errors** from last iteration
2. **Address devil's advocate FATAL_FLAW** (if severity > 6)
3. **Address lowest-scoring member's WEAKNESS** 
4. **Address stated blockers** that haven't been tackled yet
5. **Exploit success** — if last keep improved CFO score, try another financial angle
6. **Combine near-misses** — two individually insufficient changes together
7. **Simplify** — remove complexity while maintaining score
8. **Go radical** — when incremental changes plateau, try a fundamentally different approach

**One-sentence test**: If the description needs "and" between unrelated operations → split into two iterations.

## Phase 3: MODIFY (one atomic change)

Make exactly ONE focused change to the design documents.

Rules:
- Change `design/**/*.md` files only
- NEVER modify `board/**/*` (that's the immutable evaluation system)
- Write the change description BEFORE making the edit
- The change should be describable in one sentence

Examples of good atomic changes:
- "Add tiered pricing model to business-model.md"
- "Rewrite the data pipeline section in architecture.md to address scalability concern"
- "Add government subsidy application strategy to go-to-market.md"
- "Simplify overview.md by removing redundant value proposition paragraphs"

Examples of bad changes (not atomic):
- "Rewrite business model AND add new tech architecture" (two things)
- "General improvements across all documents" (unfocused)

## Phase 4: COMMIT (before verification)

```bash
# Stage only design files that changed
git add .autoboard/design/<changed-files>

# Check there's actually something to commit
git diff --cached --quiet
# If exit code 0 → no changes → log as "no_op", skip to Phase 8

# Commit with descriptive message
git commit -m "experiment(design): <one-line description>"
```

If pre-commit hooks block the commit:
1. Read hook error
2. If fixable (formatting, lint) → fix and retry
3. If unfixable → log as `hook_blocked`, revert changes, skip to Phase 8
4. **NEVER use --no-verify**

## Phase 5: VERIFY (three-layer evaluation)

Run the evaluation protocol (see `references/evaluation-protocol.md`):

1. **Layer 1**: Run all board members in parallel → collect scores → weighted average
2. **Layer 2**: Run devil's advocate → collect severity + fatal flaw
3. **Layer 3**: Check if blind jury triggers → if yes, run jury protocol

Record all outputs for the log.

## Phase 6: DECIDE

Apply the combined decision logic from `evaluation-protocol.md`:

| Decision | Git Action | Log Status |
|----------|-----------|------------|
| KEEP | commit stays | `keep` |
| KEEP_WARNING | commit stays, flag for human | `keep_warning` |
| DISCARD | `git revert HEAD --no-edit` | `discard` |
| JURY_OVERRIDE | `git revert HEAD --no-edit` | `jury_override` |
| PAUSE | stop loop, alert human | `pause` |

**Revert strategy**: 
- Prefer `git revert` (preserves history for learning)
- Fallback to `git reset --hard HEAD~1` only if revert causes merge conflicts

**Simplicity override** (from Karpathy):
- Score improved by <0.5 but design got more complex → DISCARD
- Score unchanged but design got simpler → KEEP
- Score improved by <0.5 from deleting content → KEEP

## Phase 7: LOG

Append to `results/autoresearch-results.tsv`:

```
iter  commit   score  delta  devil_sev  jury       blocker_addr  status    description         member_scores                              weaknesses
14    a1b2c3d  72.5   +4.2   3          -          yes           keep      add tiered pricing   CEO:8.0,CFO:7.5,CTO:7.0,User:7.5,...     CFO:margin_unclear
15    e4f5g6h  71.8   -0.7   5          -          no            discard   simplify onboarding  CEO:7.5,CFO:7.5,CTO:7.0,User:6.5,...     User:flow_confusing
16    i7j8k9l  73.1   +0.6   2          new_wins   yes           jury_confirm  add gov subsidy  CEO:8.0,CFO:7.8,CTO:7.0,User:7.5,...     CTO:integration_risk
```

**Do NOT commit results.tsv** — keep it gitignored.

## Phase 8: REPEAT / CHECK

```python
if status == "pause":
    # Stop loop, present report to user
    generate_report()
    wait_for_human()

elif iteration_count >= max_iterations:
    # User's chosen limit reached
    generate_final_report()
    stop()

elif iteration_count % review_interval == 0:
    # Human review checkpoint
    generate_interim_report()
    wait_for_human()

elif consecutive_discards >= 5:
    # Stuck detection
    escalate_strategy()  # See escalation protocol below
    continue_loop()

else:
    # Normal continuation
    continue_loop()  # Back to Phase 1
```

## Stuck Escalation Protocol

Triggered after 5 consecutive discards:

```
Level 1 (5 discards): Re-read everything
├── Re-read all design docs from scratch
├── Re-read project-profile.md, especially blockers
├── Review full results.tsv for patterns
└── Look for the member with the lowest persistent score

Level 2 (7 discards): Cross-reference
├── Combine 2-3 previously near-successful changes
├── Try the OPPOSITE direction of recent attempts
└── Focus exclusively on devil's advocate recommendations

Level 3 (10 discards): Radical or stop
├── Attempt radical restructuring of lowest-scoring module
├── If still failing → PAUSE and report to user
└── Message: "I've tried [N] approaches without improvement. 
    The persistent weakness is [X]. Here's what I've tried: [list].
    Should I try a fundamentally different direction, or would you 
    like to provide guidance?"
```

## Report Format

Generated for `/autoboard:report`, human checkpoints, and final summary:

```markdown
# Autoboard Progress Report

## Summary
- Iterations completed: X / Y
- Current score: Z (started at W, delta: +/- N)
- Keep rate: A% (B keeps out of X iterations)

## Score Trend
[ASCII chart or table showing score progression]

## Member Score Breakdown
| Member | Current | Best | Trend | Persistent Weakness |
|--------|---------|------|-------|-------------------|
| CEO    | 8.0     | 8.5  | ↗    | team_scaling       |
| CFO    | 6.5     | 7.0  | →    | unit_economics     |
| ...    | ...     | ...  | ...  | ...               |

## Blocker Resolution Status
| Blocker | Status | Iterations Addressing It |
|---------|--------|------------------------|
| [blocker 1] | partially addressed | #3, #7, #14 |
| [blocker 2] | not yet addressed   | - |

## Devil's Advocate Concerns
- Most frequent FATAL_FLAW: [X]
- Current SEVERITY trend: [rising/stable/declining]
- GAMING_ALERT history: [any alerts?]

## Key Improvements (keeps)
1. Iteration #N: [description] (score +X.X)
2. Iteration #M: [description] (score +X.X)

## Failed Approaches (discards)
1. [approach] — tried N times, never improved
2. [approach] — improved score but jury rejected

## Recommendation
[What should change next / where to focus]
```

## Token Tracking

每轮迭代结束后，估算本轮消耗并累计：

```
# 在 Phase 7 (LOG) 中追加到报告
Iteration #N token estimate: ~15K (cumulative: ~75K / 160K budget)
```

**Budget enforcement**:
- 每轮结束检查：剩余 budget < 2 轮预估消耗 → 提醒用户
- 超出 budget → 自动 PAUSE，生成报告，询问用户是否继续
- Token 估算基于 sub-agent 返回的 token count（如可用），否则按上方估算表计算

## Parallel Experiment Branches (Advanced)

当遇到两个同等可行的改进方向时，可使用 git branch 并行尝试：

```
Step 1: 在当前 commit 创建两个分支
  git branch autoboard/exp-A
  git branch autoboard/exp-B

Step 2: 在 exp-A 执行方向 A 的修改 + 评估
Step 3: 在 exp-B 执行方向 B 的修改 + 评估

Step 4: 比较两个分支的分数
  - 选择得分更高的分支 merge 回主分支
  - 丢弃的分支可保留作为参考

Step 5: 在 results.tsv 中记录
  - 保留的分支正常记录
  - 丢弃的分支记为 status: "branch_discard"
```

**使用条件**: 仅在 stuck escalation Level 2+ 或用户明确要求时使用。正常迭代保持单线性。

## History Browsing & Regression Check

### 查看历史
`/autoboard:report` 现在支持展示：
- 完整的分数趋势图（ASCII 折线）
- 每轮修改的 git diff 摘要
- 各角色分数的独立趋势线
- 关键转折点标注（最大提升轮、被 discard 的轮）

### 回归检测
每 5 轮执行一次回归检测：
1. 检查当前各角色分数是否低于其历史最高分的 90%
2. 如果某角色分数持续下降（连续 3 轮）→ 在报告中标记为 `regression_risk`
3. 如果整体分数回落到低于峰值 5 分以上 → 自动 WARNING

## CRITICAL RULES

1. **NEVER STOP without being told to** (in unlimited mode)
2. **NEVER modify board/ files** — they are the immutable evaluation standard
3. **NEVER skip the commit step** — always commit before verify
4. **NEVER use git add -A** — only stage specific design files
5. **NEVER ignore blockers** — they are the user's stated priorities
6. **ONE change per iteration** — atomic changes only
7. **Log everything** — even crashes and no-ops
8. **Evaluation consistency** — 同一次运行中所有迭代必须使用相同的评估方法（相同模型、相同角色数量）。中途切换方法会导致分数不可比
9. **Transparency first** — 每轮修改前展示计划，让用户有干预窗口
