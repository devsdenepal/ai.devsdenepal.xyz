---
layout: article
title: "Should AI Companies Agree on Limits to Their Own Models?"
description: "OpenAI Chief Scientist Jakub Pachocki proposed tying industry-wide AI development pauses to base-model perplexity thresholds, sparking debate over what cross-entropy loss can and cannot govern."
date: 2026-11-28
author: "Inside Dev Editorial"
category: "AI Research"
tags:
  - Perplexity
  - AI Governance
  - Pretraining
  - Alignment
featured_image: "/assets/images/ai-development-limits.webp"
featured_image_alt: "Chart of OpenAI log-perplexity benchmarks from GPT-3.5 through 2026 frontier models and the proposed 0.68-0.70 governance band"
featured: false
status: published
sources:
  - title: "Perplexity and Intelligence"
    url: "https://openai.com/index/perplexity-and-intelligence/"
    publisher: "OpenAI (Jakub Pachocki)"
---

On November 22, 2026, OpenAI Chief Scientist Jakub Pachocki published an essay titled *Perplexity and Intelligence*, disclosing internal pretraining loss figures for OpenAI's flagship models and proposing that frontier AI developers agree on shared capability limits tied to perplexity thresholds.

Task benchmarks saturate rapidly as models improve. Evaluation suites built for GPT-3 became obsolete by GPT-4, and coding or math tests written two years ago often top out near ceiling scores today. Pachocki's argument begins from a narrower premise: underneath specialized fine-tuning and agentic scaffolds, modern AI systems still rely on pretraining a general-purpose next-token compressor on vast unstructured corpora.

## What OpenAI Disclosed About Log-Perplexity

Perplexity, tracked in practice as log-perplexity or cross-entropy loss on a fixed held-out evaluation dataset, measures how accurately a base model predicts unseen tokens. Lower values indicate stronger compression and predictive fit. In footnotes to the essay, Pachocki clarified that OpenAI's long-running held-out dataset is drawn from an internal codebase snapshot tracked consistently since GPT-3.5.

OpenAI published four historical reference bands alongside a forward warning:

| Model Generation | Reported Log-Perplexity | Observed Capability Regime |
|---|---|---|
| GPT-3.5 | ~0.99 | Fluent conversation (initial ChatGPT) |
| GPT-4 | ~0.91 | Productive chain-of-thought reasoning |
| 2026 frontier models | Below 0.80 | Emergent math and cybersecurity capabilities |
| Forecast window | ~0.68 to 0.70 | Anticipated emergence of unmapped capabilities |

Pachocki noted that it was not predictable in advance which specific capabilities would appear at each loss threshold. Rather, sharper compression yielded latent abilities that post-training methods then surfaced. Because AI systems are now contributing design improvements to algorithmic pretraining research itself, he warned that pretraining progress could accelerate sharply as soon as 2027, outpacing alignment auditing tools such as chain-of-thought monitors.

To prevent an unmonitored jump into the `0.68` to `0.70` range, Pachocki proposed an industry standard setting shared development limits: labs would agree not to train past agreed loss thresholds until monitoring and interpretability tools pass concrete verification milestones.

## Technical Limits of Perplexity as a Governance Metric

Even within his own essay, Pachocki listed four technical reasons why log-perplexity alone is an imperfect governance yardstick:

1. **Cross-lab dataset mismatch**: Every lab trains on different data mixtures and evaluates on private held-out corpora. A `0.78` score on OpenAI's internal codebase cannot be compared directly to another company's text or multimodal validation set without shared, uncontaminated benchmarks.
2. **Detachment from operational risk**: Perplexity measures token prediction rather than dangerous actions such as autonomous cyber exploitation, biological design assistance, or deception.
3. **Post-training blind spots**: Reinforcement learning, inference-time search, and chain-of-thought reasoning produce huge capability jumps without lowering base pretraining perplexity. A lab could respect a base-model loss cap while still unlocking higher-risk behaviors through post-training compute.
4. **Unknown entropy floor**: Because natural data contains irreducible randomness, cross-entropy loss cannot reach zero. As models approach that unknown floor, small numerical drops in loss can correspond to disproportionately large capability shifts.

## Voluntary Industry Pacts Versus Public Regulation

Supporters of Pachocki's proposal argue that downstream behavioral evaluations always lag behind deployment because evaluators only know to test for risks once they appear. Tracking a fundamental upstream indicator such as pretraining loss gives competing labs a common vocabulary before an incident occurs.

Skeptics raise enforcement objections. Voluntary coordination faces acute prisoner's dilemma incentives: commercial competitors and geopolitical rivals have strong reasons to continue scaling if verification relies on self-reporting. Without independent cryptographic or hardware-level auditing of training runs, a rival lab can adjust its validation split or rely on post-training reinforcement learning while appearing compliant on paper. Open-weight releases further complicate voluntary caps, since once model weights circulate publicly, downstream actors can fine-tune away safety guardrails regardless of upstream agreements.

Regulators have mostly relied on compute thresholds (measured in training FLOPs) and post-training red-teaming disclosures rather than cross-entropy loss. Perplexity offers researchers a sharper scientific lens on pretraining scaling, yet turning an internal research metric into an enforceable cross-industry boundary remains an unresolved governance problem.
