---
name: paper-to-rules
description: Extract exact, testable trading rules from a paper, blog post, thread or book chapter the user pastes or links — signal formula, universe, timing, sizing, costs, assumptions, and a replication plan with data needs. Use when someone drops a research source and asks "how would I actually trade/backtest this?".
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Paper → rules

## When to use / when not

- Use when: the input is an existing research source (paper/thread/post) that must become rules.
- Do not use for: a user's own vague idea with no source (use `strategy-spec`); running the backtest (use `honest-backtest`).

## Workflow

1. **Read the source; summarize in your own words.** Never paste long passages from papers/books/blogs — paraphrase and link/cite (authors, year, title, journal where available).
2. **Extract the rules as a table:** universe, signal formula, formation/holding windows, entry/exit, weighting, rebalance, costs assumed in the paper, sample period, reported metrics.
3. **List implicit assumptions the paper makes** that a replication must decide: publication lags, transaction-cost model, survivorship handling, dividends/borrow, data vendor differences.
4. **Flag what will not replicate.** Data-mining risk (how many variants the authors plausibly tried), regime dependence, capacity, post-publication decay. State the honest prior: published Sharpe usually shrinks live.
5. **Write the replication plan:** data needed (point-in-time!), the exact first test, the rejection rule, and how the result will be judged (net/gross × full/hold-out, t-stat). Hand off to `honest-backtest` for implementation — do not code the full backtest here unless asked.

## Output format

Source citation → rules table → assumptions/gaps list → replication plan with rejection rule. Mark anything the source does not specify as **unspecified** rather than inventing it.

## Worked example

Rules-table excerpt: 'Universe: US equities 1963-2023 | Signal: top-decile book-to-market | Rebalance: annual, July | Paper costs: 0 bps (unspecified: borrow, survivorship) -> replication must add both before judging.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Copying paper text wholesale; inventing unspecified details; importing published Sharpe as expected live performance.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/paper-to-rules` directly; check it is installed at `~/.claude/skills/paper-to-rules/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/workflows.md` — pipeline context (this is step 2: paper → rules).
- `references/glossary.md` — plain-English terms, when present.
