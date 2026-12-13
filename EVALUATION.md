# Evaluation protocol

## What changes?

For an adapter comparison, keep the base checkpoint, prompt bytes, schema, validator, evidence rules, and inference configuration fixed. Change only whether an existing adapter is enabled. Assign both conditions the same source inputs and use counterbalanced request order. Exclude warmups from formal measurements and retain incomplete attempts in the run accounting.

Keep development and blind evaluation sets separate by source family, not simply by excerpt. Record model and adapter versions, tokenizer and prompt/schema hashes, per-arm call and token budgets, scoring rules, and whether any recovery step changed what was scored.

## What counts?

| Measure | Check |
| --- | --- |
| Format validity | Does the raw reply parse and satisfy the schema without cleanup? |
| Evidence-backed correctness | Is each output field supported by its cited source, value, unit, and location where required? |
| Verified coverage | How many gold fields were recovered with acceptable evidence? Report missing evidence separately. |
| Correct abstention | Does the system leave unsupported fields unset rather than guessing? |
| Completed work | How many usable schemas complete, at what latency and total cost, including failed requests? |

A response repaired by removing a Markdown fence belongs in a separate diagnostic, not the strict score. A nonempty response is a delivery signal, not semantic accuracy. Report paired outcomes by independent source family and keep exploratory results separate from promotion decisions.

## Worked example (fictional, not a benchmark result)

Suppose an excerpt explicitly defines a field named `temperature` in °C but does not identify a sensor model. A valid raw JSON candidate with the correct field, unit, and citation earns one verified field. A candidate that invents a sensor model is penalized even if the entire reply passes JSON Schema. If the same correct field appears inside a Markdown fence, it can count in a format-recovery diagnostic but not as strict raw output. This is why format validity, coverage, and unsupported additions each need their own column.
