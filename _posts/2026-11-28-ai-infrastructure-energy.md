---
layout: article
title: "The Hidden Infrastructure Cost Behind the AI Boom"
description: "Surging AI cluster power density is colliding with multi-year grid interconnection queues, rising regional electricity shares in Virginia and Ireland, and growing public opposition."
date: 2026-11-28
author: "Inside Dev Editorial"
category: "AI Engineering"
tags:
  - Data Centres
  - Power Grids
  - Energy Infrastructure
  - Compute Economics
featured_image: "/assets/images/ai-infrastructure-energy.webp"
featured_image_alt: "Comparison of IEA global data-centre electricity demand growth and regional grid concentration in Virginia, Ireland, and the PJM market"
featured: false
status: published
sources:
  - title: "Energy and AI: Data Centres and Electricity Demand"
    url: "https://www.iea.org/reports/energy-and-ai"
    publisher: "International Energy Agency (IEA)"
  - title: "Key Questions on Energy and AI"
    url: "https://www.iea.org/reports/key-questions-on-energy-and-ai"
    publisher: "International Energy Agency (IEA, April 2026)"
  - title: "Analysis of the 2028/2029 RPM Base Residual Auction: Part A"
    url: "https://www.monitoringanalytics.com/reports/reports/2026/IMM_Analysis_of_the_20282029_RPM_Base_Residual_Auction_Part_A_20261030.pdf"
    publisher: "Monitoring Analytics (Independent Market Monitor for PJM)"
---

Software debates around artificial intelligence focus on model weights, benchmarks, and API pricing. Running those models at scale depends on a slower physical layer: high-voltage substations, transmission corridors, industrial cooling loops, and baseload electricity generation.

Data compiled by the International Energy Agency (IEA) in its *Energy and AI* flagship report (2025) and its April 16, 2026 follow-up, *Key Questions on Energy and AI*, tracks how fast computing demand is reshaping electricity planning. Globally, measured data-centre electricity consumption stood at roughly 415 terawatt-hours (TWh) in 2024, representing about 1.5% of global electricity demand. In 2025, consumption rose roughly 17% to an estimated 485 TWh, backed by $565 billion in global data-centre capital spending.

## Projections Versus Measured Consumption

Global averages obscure extreme regional clustering, and industry forecasts must be separated from metered demand. In its central scenario, the IEA projects global data-centre electricity use to roughly double to around 945 to 950 TWh by 2030, or roughly 3% of global demand, with AI-optimized capacity driving approximately three-quarters of that growth.

At national and regional levels, geographical context changes the picture dramatically:

- **United States**: Accounting for roughly 45% of global data-centre electricity consumption, U.S. facilities currently draw around 5% of national electricity, with projections reaching 11% to 12% by 2030 under rapid buildout scenarios.
- **Virginia**: Northern Virginia hosts the world's largest concentration of commercial data centres, where facilities account for roughly 25% to 26% of total state electricity consumption.
- **Ireland**: Metered national data show data centres consuming roughly 22% to 23% of Ireland's electricity supply, rivaling total residential household demand across the country.

Not every data centre carries the same electrical or thermal footprint. Legacy enterprise facilities and web-hosting halls operate at modest rack densities with variable utilization. Purpose-built AI training clusters draw 100 kilowatts or more per server rack, run near continuous peak load for weeks during pretraining, and require liquid cooling systems that trade off water consumption against higher-power mechanical chillers.

## The Grid Timing Mismatch

The binding constraint on AI expansion in several regions is not capital or server assembly, but transmission lead times. Developers can permit, build, and equip a large data-centre campus in one to five years. Building high-voltage transmission lines, transformers, and new power plants routinely takes five to fifteen years. According to the IEA, more than 2,500 gigawatts (GW) of generation and storage projects remain stalled in global grid interconnection queues.

In the United States, that mismatch has spilled directly into wholesale power pricing. PJM Interconnection, which coordinates the grid across 13 mid-Atlantic and Midwestern states plus Washington, D.C., has seen forecast data-centre loads overwhelm reserve margins. In its October 30, 2026 analysis of the 2028/2029 Base Residual Auction, PJM's Independent Market Monitor, Monitoring Analytics, documented a capacity shortfall of nearly 6.8 GW below reliability targets and sharp price spikes across constrained zones. Ratepayer advocates across multiple PJM states formally urged the grid operator to delay subsequent auctions, arguing that factoring speculative data-centre load requests into capacity forecasts pushes billions of dollars in grid upgrade costs onto residential and commercial utility bills.

## Local Opposition and Economic Trade-Offs

As power costs and land demands rise, data-centre siting has moved from routine municipal permitting into contested local politics across North America and Europe. Residents near proposed campuses raise four recurring objections: higher monthly electricity bills, heavy local water draw for evaporative cooling, low-frequency noise and emissions from diesel backup generators, and industrial rezoning of farmland or greenfields.

Hyperscalers and utilities are testing workarounds that bypass congested public grids, including behind-the-meter power agreements co-located at nuclear plants, dedicated renewable microgrids paired with utility-scale battery storage, and stricter tariff rules requiring large-load customers to fund their own generation and substation upgrades. Each option raises capital expenditure per megawatt and lengthens deployment timelines, turning power engineering into a primary competitive moat for AI infrastructure operators.
