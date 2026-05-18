# Benchmarking AI Agents Beyond Models

**A Claude Code skill — decompose AI agent benchmark scores into model contribution vs harness contribution so numbers predict your reality.**

> A benchmark score measures model + reference harness in the benchmark
> environment — not what you'll get in yours. This skill teaches Claude to
> read agent benchmarks correctly and run harness-aware evaluations.

---

## What it does

Exposes the benchmark blind spot, gives the performance-decomposition model
(production = model × harness multiplier), a five-step harness-aware evaluation
protocol, and rules for interpreting published comparisons.

## When to use it

When interpreting AI coding-agent benchmark results, when an agent
underperforms relative to benchmark expectations, or when leadership is making
procurement decisions from published model comparisons.

## When NOT to use

- To score a platform's structural dimensions for selection → use [`evaluating-ai-harness-dimensions`](https://github.com/kopias/evaluating-ai-harness-dimensions).
- To route tasks between platforms → use [`routing-work-across-ai-harnesses`](https://github.com/kopias/routing-work-across-ai-harnesses).

## Related skills

- [`evaluating-ai-harness-dimensions`](https://github.com/kopias/evaluating-ai-harness-dimensions) — the selection scorecard counterpart
- [`auditing-intelligence-context-fit`](https://github.com/kopias/auditing-intelligence-context-fit) — model-tier vs context-complexity fit
- [`routing-work-across-ai-harnesses`](https://github.com/kopias/routing-work-across-ai-harnesses) — act on the decomposition operationally

## Install

The skill lives in the [`benchmarking-ai-agents-beyond-models/`](benchmarking-ai-agents-beyond-models)
folder (this README is for humans and is **not** part of the skill).

```bash
git clone https://github.com/kopias/benchmarking-ai-agents-beyond-models.git
cp -r benchmarking-ai-agents-beyond-models/benchmarking-ai-agents-beyond-models ~/.claude/skills/
```

Claude Code picks the skill up automatically on relevant tasks.
