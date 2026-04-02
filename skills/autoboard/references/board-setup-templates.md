# Board Setup Templates — Runtime File Generation

When `/autoboard` or `/autoboard:board` initializes a project, create the following files under `.autoboard/board/`. These are runtime files specific to each project, not part of the skill itself.

## Directory Structure to Create

```
.autoboard/board/
├── board-config.md        # Committee config (generated from presets)
├── members/
│   ├── member-ceo.md      # One file per board member
│   ├── member-cfo.md
│   ├── member-cto.md
│   ├── member-user.md
│   ├── member-partner.md
│   ├── member-gov.md
│   ├── member-public.md
│   └── member-investor.md
├── devil-advocate.md      # Devil's advocate instructions
└── blind-jury.md          # Blind jury rules
```

## board-config.md Template

```markdown
# Board Configuration

## Preset: [Balanced / Investor-focused / User-focused / Policy-focused / Industry:XXX / Custom]

## Members & Weights
| Role | Weight | Role Card |
|------|--------|-----------|
| CEO | 15% | members/member-ceo.md |
| CFO | 15% | members/member-cfo.md |
| CTO | 12% | members/member-cto.md |
| User | 15% | members/member-user.md |
| Partner | 12% | members/member-partner.md |
| Gov | 10% | members/member-gov.md |
| Public | 8% | members/member-public.md |
| Investor | 13% | members/member-investor.md |

## Evaluation Settings
- jury_model: [same / sonnet / opus] (default: same)
- partial_evaluation: [enabled / disabled] (default: disabled)
- token_budget: [80K / 160K / 320K / custom] (default: none)
```

## Member Role Card Template

Each `members/member-*.md` file should contain the full role card from `board-presets.md`. Copy the relevant role card verbatim — this makes each member's instructions self-contained and allows future per-project customization.

## devil-advocate.md Template

Copy the Devil's Advocate Prompt section from `evaluation-protocol.md` into this file. The file exists so the evaluation loop can load it independently without parsing the full protocol doc.

```markdown
# Devil's Advocate

[Copy the full ## Devil's Advocate Prompt section from evaluation-protocol.md]
```

## blind-jury.md Template

Copy the Blind Jury section from `evaluation-protocol.md`.

```markdown
# Blind Jury Rules

[Copy the full ## Juror Prompt Template section from evaluation-protocol.md]

## Trigger Conditions
[Copy from evaluation-protocol.md]

## Cross-Model Config
jury_model: [inherit from board-config.md jury_model setting]
```

## Setup Checklist

When initializing a new project's board:

1. Ask user to select preset (Balanced / industry-specific / custom)
2. Create `board-config.md` with selected preset
3. Create individual `members/member-*.md` files from `board-presets.md` role cards
4. Create `devil-advocate.md` from evaluation protocol
5. Create `blind-jury.md` from evaluation protocol
6. Confirm all files created: `ls -la .autoboard/board/ .autoboard/board/members/`
7. Show summary to user for confirmation
