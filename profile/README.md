# NEU-DataSpark

A Northeastern University team that builds tools for doing research with an LLM in a way someone else can check, and publishes the studies run with them.

## Paperflow

[Paperflow](https://paperflow.hagicode.com) is a TypeScript CLI plus a set of LLM skills. The CLI keeps a study's folders, definitions and the links between research objects in an agreed structure, and checks that the study is complete. The skills take an LLM and the person working with it through the cycle: register a source, draft a hypothesis, split it into questions, freeze the decision rule, build the product, write the report, then write the paper. Paperflow does not judge conclusions.

| Repository | What it is |
| --- | --- |
| [paperflow](https://github.com/NEU-DataSpark/paperflow) | The CLI and the skills |
| [paperflow.docs](https://github.com/NEU-DataSpark/paperflow.docs) | Documentation site: guide, architecture, decisions, FAQ (Astro + Starlight) |
| [paperflow-viewer](https://github.com/NEU-DataSpark/paperflow-viewer) | Docker container that renders a study's results as a static site (Astro) |
| [paperflow-demo](https://github.com/NEU-DataSpark/paperflow-demo) | Simulated associativity study; also the CLI's validation target |
| [paperflow-demo-asr-compressed-audio](https://github.com/NEU-DataSpark/paperflow-demo-asr-compressed-audio) | Demo study: does compressing audio change ASR accuracy, cost and speed? |

## Studies and shared code

- [speech-summary-breakeven](https://github.com/NEU-DataSpark/speech-summary-breakeven): website and demo for *The Break-Even Point of Speech-to-Summary AI*. [Read it online](https://neu-dataspark.github.io/speech-summary-breakeven/).
- [hpc-core](https://github.com/NEU-DataSpark/hpc-core): shared Python packages for remote HPC operations: transport, Slurm scheduler parsing, the run-report contract and metrics.
