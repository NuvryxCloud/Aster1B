# Aster1B

**A compact foundation model for reverse engineering and technical code understanding.**

Developed by **Nuvryx Cloud** · Active research and development

[Hugging Face model page](https://huggingface.co/NuvryxCloud/Aster1B) · [Nuvryx Cloud](https://nuvryxcloud.com)

---

## Overview

Aster1B is an independently developed language model designed for focused technical applications, with an emphasis on authorized reverse engineering, program comprehension, and analytical reasoning.

Our objective is to explore how much reliable technical capability can be achieved within a compact, approximately one-billion-parameter model. Rather than pursuing general-purpose scale alone, Aster1B is being developed around the principles of specialization, computational efficiency, and measurable correctness.

Aster1B is currently undergoing foundation training. Its capabilities are still evolving and the model is not yet available for production use.

## Model details

| Specification | Description |
| --- | --- |
| Model | Aster1B |
| Developer | Nuvryx Cloud |
| Architecture | Dense decoder-only Transformer |
| Model size | 998,344,704 parameters |
| Training origin | Independently developed and trained from scratch |
| Primary languages | English and Dutch |
| Research focus | Authorized reverse engineering, code understanding, and technical analysis |
| Development stage | Foundation training in progress |
| Model weights | Private; not currently distributed |
| API availability | Planned; not yet released |

## Technical specifications

Aster1B is built on a compact, dense decoder-only Transformer architecture. The following specifications describe its current configuration during active development.

| Specification | Aster1B |
| --- | --- |
| Architecture | Dense decoder-only Transformer |
| Parameters | 998,344,704 |
| Transformer layers | 24 |
| Hidden dimension | 2,048 |
| Attention heads | 16 |
| Key/value (KV) heads | 4 |
| Attention mechanism | Grouped Query Attention (GQA) |
| Feedforward dimension | 4,608 |
| Activation function | SwiGLU |
| Normalization | RMSNorm |
| Positional encoding | Rotary Position Embeddings (RoPE) |
| Vocabulary size | 32,768 tokens |
| Optimizer | AdamW |
| Training precision | Mixed precision (BF16/FP32) |
| Maximum configured input length | 128,000 tokens |
| Maximum configured output length | 64,000 tokens |

**Context-length note:** These are configured input and output limits, not guarantees of validated long-context accuracy, reliable generation at those lengths, or production API limits. Long-context reliability remains subject to evaluation.

## Research focus

Aster1B is intended to support legitimate software understanding and technical research, including:

- Understanding and documenting existing source code.
- Interpreting compiled program behavior in authorized research and educational environments.
- Supporting software maintenance, interoperability, and analysis of software owned by or licensed to the user.
- Explaining technical concepts, algorithms, and program logic.
- Producing understandable, verifiable technical explanations.

These are development objectives, not claims of currently validated performance.

## Development philosophy

We are developing Aster1B with an emphasis on:

- **Compact architecture:** investigating the capabilities and practical efficiency of a smaller foundation model.
- **Technical specialization:** prioritizing depth in a focused domain over claims of universal expertise.
- **Reliable outputs:** assessing factual accuracy, clarity, consistency, and appropriate handling of uncertainty.
- **Evaluation-led development:** using controlled, independent tests to measure progress and identify limitations.
- **Responsible deployment:** limiting use to lawful, authorized applications and applying appropriate safeguards before release.

## Training and evaluation status

Foundation training is currently in progress. Development includes language understanding, programming concepts, mathematical and logical reasoning, and technical communication.

The interim benchmark snapshot below reports an aggregate training-token count and selected results. Standardized independent evaluation remains pending. Detailed datasets, checkpoints, and model weights remain private.

No claims of parity with other models, benchmark leadership, or production readiness are made at this time.

## Interim benchmark snapshot · checkpoint 118,131

**Research update · 20 December 2026.** Aster1B has processed approximately **9 billion training tokens** and remains in foundation training. The model weights and API are not public. The figures below are an interim snapshot, not a release evaluation.

| Training and benchmark | Aster1B · 118,131 | Gemma 3 1B · base | Llama 3.2 1B · instruct | SmolLM2 1.7B · instruct | Qwen2.5 1.5B · instruct |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training tokens | ~9 billion processed | 2 trillion | Up to 9 trillion (model family) | 11 trillion before instruct training | Up to 18 trillion (model family) |
| Approximate ratio to Aster | 1× | 222× | Not established for this size | 1,222× | Not established for this size |
| HellaSwag | 27.72% | 62.3% | 56.1% | 66.1% | 60.9% |
| ARC-Easy | 33.88% | 73.0% | — | — | — |
| ARC-Challenge | 17.41% | 38.4% | 59.4% | — | — |
| PIQA | 58.32% | 73.8% | 72.3% | 74.4% | 73.2% |
| WinoGrande | 49.57% | 58.2% | — | — | — |
| BoolQ | 57.95% | 63.2% | — | — | — |
| MMLU | 23.32% | — | 49.3% | — | — |
| MMLU-Pro | 0.008% | — | 12.7% | 19.3% | 24.2% |
| GSM8K | 0.38% | — | 26.8% | 48.2% | 42.8% |
| BBH | 0% | 28.4% | 27.6% | 32.2% | 35.3% |
| IFEval | 12.94% | — | 53.5% | 56.7% | 47.4% |
| HumanEval | 0.61% | — | — | — | — |
| MBPP | 0% | — | — | — | — |
| SQuAD-NL · F1 | 31.60% | — | — | — | — |
| RULER 4K · local subset | 79.60% | — | — | — | — |
| Aster internal technical functions · four architectures | 153/325 | — | — | — | — |

**How to read this table.** Aster scores come from our internal checkpoint 118,131 evaluation. External scores are reported by the respective model developers or cards; prompts, shot settings, scoring, model variants, and test subsets may differ. These figures are context, **not an apples-to-apples ranking**. The family-wide token figures for Llama and Qwen are not verified per-size training counts; no precise multiple is inferred from them. Training tokens are not a measure of capability by themselves. Aster's RULER result uses a local 500-question 4K subset, and its technical test is internal; no external model result is available on these exact tests. An em dash means no comparable figure is included, not a zero score.

Aster1B is progressing through foundation training in stages. Checkpoint 118,131 is an intermediate measurement; subsequent training blocks and evaluations will cover mathematics, code, instruction following, and technical generalization. We will publish further checkpoints as they are validated.

External model documentation: [Gemma 3 1B](https://huggingface.co/google/gemma-3-1b-pt) · [Llama 3.2 1B Instruct](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) · [SmolLM2 1.7B Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct) · [Qwen2.5 1.5B Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct).

## Development roadmap

| Milestone | Status |
| --- | --- |
| Foundation model development | In progress |
| Technical specialization and capability assessment | In development |
| Independent evaluation and reliability testing | Planned |
| Restricted developer preview | Planned |
| Hosted API beta | Planned |
| Production API release | Pending quality and safety validation |

Release dates and supported capabilities will be announced once validated. Milestones are subject to change based on evaluation findings.

## Intended use and limitations

Aster1B is a research-stage model. Its outputs may contain inaccurate interpretations, incorrect code, incomplete reasoning, or unsupported conclusions. Any future outputs should be independently reviewed before being relied upon.

The intended scope is legitimate software analysis, education, maintenance, and research in environments where the user has permission to operate. Unauthorized access, exploitation of third-party systems, circumvention of security controls, and other harmful or unlawful uses are outside the intended scope.

## Availability and access

This repository is the public documentation and development information hub for Aster1B. It does not contain model weights, training code, private datasets, or a runnable inference implementation.

Nuvryx Cloud plans to make supported model capabilities accessible through a hosted API following development and validation. Access terms, pricing, availability, and technical documentation will be announced separately.

Follow the project on [Hugging Face](https://huggingface.co/NuvryxCloud/Aster1B) for model updates. General research questions and feedback can be shared through GitHub Issues.

## About Nuvryx Cloud

Nuvryx Cloud is developing its own AI models, with a focus on specialized intelligence, efficient model architectures, and practical developer-facing applications.

Aster1B is part of that ongoing research and development direction.

**Website:** [nuvryxcloud.com](https://nuvryxcloud.com)

---

Model weights and internal research materials remain private. Publication of this documentation does not constitute a release or license of the model.

© Nuvryx Cloud
