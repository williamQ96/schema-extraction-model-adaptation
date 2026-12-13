# Schema Extraction: Model Adaptation & Evaluation

This portfolio describes how I evaluate changes to language models inside a scientific schema-extraction workflow. The goal is to recover fields that a reader can trace back to a paper or dataset, and to leave unsupported fields unknown.

1. **Extract and verify.** The [Schema Study harness](https://github.com/williamQ96/schema_study) prepares paper excerpts and dataset evidence, calls language models, and validates structured candidates against the source.
2. **Adapt and test.** [Evaluation protocol](EVALUATION.md) describes an adapter-off/on comparison and how to tell format compliance, evidence accuracy, and abstention apart. [Research routes](ROADMAP.md) explains where fine-tuning, targeted edits, capacity growth, external memory, and model ensembles fit.
3. **Make provenance inspectable.** [Patra AI Cards](https://patra.pods.icicleai.tapis.io/) is a related project from the University of Oregon's Plale Lab and the NSF-funded [ICICLE AI Institute](https://icicle.osu.edu/cyberinfrastructure/software). I contributed to its frontend, including catalog routing and embedded sign-in. Patra is a companion effort for making metadata inspectable, not a deployment claim for the models described here.

Related research: “Towards Model Replication Under Data Inaccessibility,” [IEEE Workshop on Curation and Contextualization of Extreme Datasets, IEEE BigData 2026](https://extremedatacurationworkshop.github.io/schedule/). This repository is a methods portfolio, not the paper's artifact package or a model release. It contains no internal experiment logs, unpublished metrics, training data, or weights.
