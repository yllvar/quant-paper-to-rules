---
name: paper-to-rules
description: Extract exact, testable trading rules from a paper, blog post, thread or book chapter the user pastes or links — signal formula, universe, timing, sizing, costs, assumptions, and a replication plan with data needs. Use when someone drops a research source and asks "how would I actually trade/backtest this?".
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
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

## References

- `references/workflows.md` — pipeline context (this is step 2: paper → rules).
- `references/glossary.md` — plain-English terms, when present.
