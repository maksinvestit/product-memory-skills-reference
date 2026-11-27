# Product Memory — synthetic worked example

A fictional learning app, DemoLearn, needs to understand difficulty finding the next lesson. Everything here is synthetic: no real interviews, product metrics, customer data or business outcomes.

Start with [the source](vault/raw/demo-interview.md), then [insight](vault/wiki/insight.md), [hypothesis](vault/wiki/hypothesis.md), [draft decision](vault/wiki/decision.md) and [planned experiment](vault/wiki/experiment.md). All pages are linked from [the index](vault/wiki/index.md).

The intended demonstration is a traceable product reasoning chain. No experiment has run and there is no evidence of conversion or retention improvement.

## Check structure

From the repository root:

```bash
node skills/wiki-lint/scripts/wiki-lint-core.mjs examples/product-memory/vault --strict
```

## Evaluate answers separately

Use [questions.md](questions.md). A valid answer cites the relevant page and states uncertainty. Compare baseline and with-wiki answers only after both have actually been collected. This fixture is not an LLM benchmark result.
