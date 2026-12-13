# Model improvement routes

The five routes below are research directions, not a claim that every route has been trained, deployed, or shown to improve extraction.

| Route | Research question | Comparison needed |
| --- | --- | --- |
| Supervised fine-tuning | Does adapting a model improve evidence-backed extraction without reducing correct abstention? | Same base model with adapter off/on, then blind evaluation on independent source families. |
| Targeted weight editing | Can a recurring extraction error be corrected without breaking neighboring behaviors? | Reproduce the error across independent development sources; compare recovery against regressions on unrelated and correctly empty inputs. |
| Capacity growth | Can added capacity preserve parent behavior before training, then improve results after a matched update? | Compare baseline and expanded models before training; after training, report both token budget and compute. |
| External memory | Does retrieval of verified prior examples improve extraction without leaking test sources? | Frozen memory versus no memory, with clean source separation, a shared scorer, and a matched budget. |
| Model ensembles | Do different models recover complementary evidence better than repeating the strongest single model? | Same call and token budgets, same verifier and aggregator, no oracle union as the main result. |

See the [evaluation protocol](EVALUATION.md) for how unsupported additions and missed fields are measured. Keep any method that improves output format but fails source verification at the diagnostic stage.
