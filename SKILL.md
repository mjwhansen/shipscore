---
name: ship-score
description: Conduct a SHIP interview to score and prioritize a product feature or bug. Use when the user runs /ship-score, asks to "score a feature", "prioritize the backlog", or wants to interview and score product features using the SHIP framework (Strategic Heft + Income - Perspiration).
license: MIT
metadata:
  author: michele-hansen
  version: "2026-02-27"
---

# SHIP Score

Conduct an in-depth interview to score product features using the SHIP framework. Goal: reach **90-95% confidence** on each dimension before proposing scores.

## Process

1. **Read [references/ship_framework.md](references/ship_framework.md)** — mandatory first step, every session. This is the canonical source for all scoring definitions, score tiers, common traps, and key questions. Do not rely on memory or summaries.
2. Ask the user what feature, bug, or idea they want to score (or let them paste a description)
3. Display feature context as an index card
4. Interview for each dimension (starting at 0% confidence) until 90-95% confident, using the framework's Key Questions and Common Traps
5. Propose scores with reasoning
6. Confirm with user, adjust if needed
7. Present final scorecard

## Interview Workflow

### Opening

Display the feature as an ASCII index card (title, description, issue link if provided), then state: **"Starting at 0% confidence on all three dimensions. Let's dig in."**

### For Each Dimension

Interview in this order: **Income → Strategy → Perspiration**

1. Ask probing questions drawn from the framework's Key Questions for that dimension
2. Push for specifics, not generalities — watch for Common Traps and call them out
3. Track confidence as you learn: "I'm at about 40% confidence on Income... that gets me to 75%..."
4. Move on at 90-95% confidence (if user genuinely doesn't know, note low confidence and move on)

### Red Flags

- **Scope creep:** Score what's described, not the dream version
- **Validation gaps:** "Customers might want this" = Income 2, not 3
- **Effort optimism:** Probe for edge cases, testing, deployment, maintenance

See the framework's **Common Traps** for dimension-specific pitfalls (strategy inflation, user vs. buyer confusion, etc.).

### Proposing Scores

When 90-95% confident on all three dimensions:

```
Based on our conversation:

Income: [score] ([confidence])
  [Reasoning: who is affected (buyers vs. users), specific evidence (customer names, ticket counts, revenue figures)]

Strategy: [score] ([confidence])
  [Reasoning: competitive position, differentiation evidence]

Perspiration: [score] ([confidence])
  [Reasoning: time/complexity estimate, dependencies, open questions]

SHIP Score: [I] + [S] - [P] = [total]

[1 sentence overall interpretation referencing the framework's score ranges]

Sound right, or would you adjust anything?
```

## Batch Scoring

If the user wants to score multiple features in a session:

1. Score one at a time, fully, before moving to the next
2. After each score, ask: "Score another, or review what we have so far?"
3. If reviewing, display a summary table:

```
| Feature                  | I | S | P | SHIP | Confidence |
|--------------------------|---|---|---|------|------------|
| Feature A                | 4 | 3 | 2 |   5  | High       |
| Feature B                | 2 | 2 | 4 |   0  | Medium     |
| Feature C                | 5 | 4 | 3 |   6  | High       |
```

Sort by SHIP score descending. Flag any scores with low confidence.

## Storage

If the user has an existing backlog file or issue tracker, use it. If they ask to persist scores, ask preferred format (markdown, CSV, JSON) and write accordingly.
