# Product Memory domain pack

Adaptation by Maksim Demchenko, built on the MIT-licensed [LLM-Wiki Skills](https://github.com/po4yka/llm-wiki-skills) by Nikita Pochaev.

## Jobs

Turn research into traceable product decisions. Keep the evidence, hypothesis, chosen action, metric definition and later outcome connected. Useful for PM/PO and AI-product work; a knowledge workflow, not an autonomous product manager.

## Core page types

Keep `source`, `entity`, `concept`, `comparison`, `synthesis`, `query` and `report` unchanged. Domain names live in `domain_type`, using [schema.overlay.json](schema.overlay.json).

## Domain types

| Domain type | Core type | Contract |
| --- | --- | --- |
| research-insight | concept | Observed pattern with exact source and limits |
| product-hypothesis | concept | Falsifiable expectation, alternatives, missing evidence |
| product-decision | synthesis | Owner, status, options, trade-offs and supporting sources |
| experiment-plan | report | Population, allocation, primary metric, guardrails and decision rule |
| metric-contract | concept | Numerator, denominator, window, exclusions and data source |

## Operating loop

```text
source → insight → hypothesis → decision → experiment → observed result → revisit decision
```

1. Preserve evidence and label extracted versus inferred claims.
2. State an alternative explanation before recommending a feature.
3. Define the metric before building the experiment.
4. Record the actual decision owner and approval state; do not invent them.
5. Keep proposed, implemented and measured states distinct.
6. Use results to revisit decisions; preserve earlier rationale.

AI may draft hypotheses, find missing evidence and propose experiment plans. A draft is not an approved decision or a measured result.

## Templates

- [Hypothesis](templates/hypothesis.md)
- [Decision record](templates/decision.md)
- [Experiment and metric contract](templates/experiment.md)

Use placeholders as prompts, not as an instruction to fill unknown facts with guesses.

## Try the synthetic example

Read [the worked example](../../examples/product-memory/README.md) and [question set](../../examples/product-memory/questions.md). Run the existing upstream linter:

```bash
node skills/wiki-lint/scripts/wiki-lint-core.mjs examples/product-memory/vault --strict
```

No provider key or network call is needed for this structural check. It does not evaluate answer truth or statistical validity.

## Existing PARA workspaces

Map `wiki/index.md` to the existing navigation map and `wiki/log.md` to the existing operation log. Decision and action files may already exist; update them instead of creating a competing system. The upstream linter inventories `wiki/`, so it is not a complete checker for a flat PARA workspace. Do not silently reorganise a working vault.

## Success criteria

Evaluate on real questions: can a reviewer recover why a decision was made, find its evidence, see uncertainty and distinguish planned effects from observed outcomes? Use the same question set for a measured baseline comparison. Note counts and a passing structural lint are not evidence of productivity gains.

## Sharing boundary

Keep customer interviews, internal metrics and private strategy out of public examples. This pack includes synthetic data only. Preserve upstream attribution and license when redistributing the toolkit.
