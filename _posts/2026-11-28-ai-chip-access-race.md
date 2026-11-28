---
layout: article
title: "The AI Race Is Becoming a Battle for Computing Power"
description: "New U.S. export rules on remote cloud clusters and tighter anti-distillation defenses are squeezing compute workarounds used by Chinese AI labs."
date: 2026-11-28
author: "Inside Dev Editorial"
category: "AI Policy"
tags:
  - Export Controls
  - Semiconductors
  - Model Distillation
  - Compute Infrastructure
featured_image: "/assets/images/ai-chip-access-race.webp"
featured_image_alt: "Diagram of the November 2026 U.S. Bureau of Industry and Security remote compute threshold and five-country licensing perimeter"
featured: true
status: published
sources:
  - title: "Addressing Remote Access to Advanced Semiconductors (Interim Final Rule, Docket No. 261116-0005)"
    url: "https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors"
    publisher: "Federal Register / U.S. Bureau of Industry and Security"
  - title: "BIS Issues Rule Addressing Remote Access to American Super-Intelligence Technology"
    url: "https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology"
    publisher: "U.S. Bureau of Industry and Security"
  - title: "Detecting and preventing distillation attacks"
    url: "https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks"
    publisher: "Anthropic"
---

On November 19, 2026, the U.S. Department of Commerce's Bureau of Industry and Security (BIS) published an interim final rule aimed at closing one of the largest remaining workarounds in semiconductor export policy: remote access to restricted chips over cloud networks.

Since 2022, successive U.S. rules blocked direct shipments of top-tier Nvidia and AMD accelerators to entities in mainland China. In response, major Chinese technology firms and independent labs shifted large training workloads onto rented GPU clusters operated in third-party jurisdictions, particularly across Southeast Asia. The November rule targets that cloud channel directly while rescinding the earlier January 2025 AI Diffusion framework.

## What the November 2026 Remote Access Rule Changes

Published under docket number `261116-0005` (`RIN 0694-AK50`) and effective immediately, the rule establishes a new worldwide end-use control under Export Administration Regulations (EAR) section `744.24` alongside country-specific licensing requirements.

Two mechanisms sit at the center of the regulation:

1. **The 12 million aggregate TPP limit**: Any exporter, reexporter, or transferor must obtain a U.S. license when supplying covered advanced computing items to a data center anywhere outside the United States that provides, or plans to provide, more than 12 million aggregate Total Processing Performance (TPP) to companies headquartered in Macau or Country Group D:5 destinations (including China). The threshold applies cumulatively across linked data centers that pool workloads and covers indirect arrangements through third-party tenants.
2. **Five-country licensing perimeter**: BIS imposed individual export license requirements on covered semiconductor shipments to or within Singapore, Malaysia, Indonesia, Thailand, and Brazil, citing diversion risks. A narrow exclusion exists for local subsidiaries of U.S.-headquartered companies, subject to monthly reporting obligations.

For cloud operators and hardware vendors, compliance now requires verifying corporate ownership trees and tracking tenant compute consumption globally rather than checking only the physical destination on a shipping manifest. Public comments on the interim rule remain open through January 19, 2027.

## Why Frontier Accelerators Remain Hard to Replace

Training frontier language and reasoning models requires tightly coupled clusters of thousands of accelerators exchanging gradients across high-bandwidth interconnects. Raw floating-point throughput matters, but memory bandwidth, interconnect topology (such as NVLink fabrics), and mature compiler ecosystems (such as CUDA) dictate whether a massive training run finishes in weeks or stalls on synchronization overhead.

When access to frontier Nvidia hardware narrows, developers face higher hardware failure rates, smaller effective batch sizes, and longer engineering cycles spent rewriting kernels for alternative silicon. Porting large-scale distributed training stacks away from CUDA to domestic platforms such as Huawei's Ascend processors and CANN software framework is underway across Chinese labs, though industry reporting indicates yield and software-maturity constraints still slow frontier-scale runs.

## Model Distillation and Frontier Lab Defenses

Hardware constraints also pushed developers toward algorithmic workarounds. Mixture-of-Experts (MoE) routing and compressed attention mechanisms such as Multi-head Latent Attention (MLA), popularized in DeepSeek's open-weight releases, reduce memory footprint and inference cost per active parameter.

Alongside architectural efficiency, U.S. labs reported systematic extraction of their own models via knowledge distillation, where a smaller student model trains on reasoning traces and responses generated by a stronger teacher model. On February 23, 2026, Anthropic disclosed that it had identified campaigns linked to DeepSeek, Moonshot, and MiniMax generating more than 16 million exchanges with Claude through roughly 24,000 fraudulent accounts in violation of regional access and service terms. Anthropic followed up on October 12, 2026 with stricter API behavioral monitoring and rate controls, alongside similar safeguards deployed by OpenAI.

## Verified Policy Versus Anticipated Consequences

The legal obligations in EAR `744.24` and Anthropic's published telemetry are documented facts. Downstream product delays, by contrast, rest on industry reporting and analyst estimates rather than official company schedules. Technology media reports in late 2026 linked tightening overseas cloud rules and stronger API anti-distillation blocks to slipped timelines for upcoming models such as Zhipu's GLM-5.5 and Moonshot AI's Kimi K4, as well as internal warnings within Chinese labs that the release cadence gap with U.S. frontier models could widen from roughly three to six months toward nine months.

Whether those delays persist depends on two variables that export rules do not control directly: how quickly domestic Chinese semiconductor fabrication scales yield on advanced packaging, and how much capability gain labs can squeeze out of post-training reinforcement learning and synthetic data on existing clusters.
