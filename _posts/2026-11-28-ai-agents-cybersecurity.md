---
layout: article
title: "AI Agents Are Changing the Economics of Cyberattacks"
description: "Amazon Threat Intelligence documented autonomous AI agents discovering and exploiting a zero-day path traversal bug in open-source medical-imaging software within minutes."
date: 2026-11-28
author: "Inside Dev Editorial"
category: "AI Security"
tags:
  - AI Agents
  - Cybersecurity
  - Zero-Day Vulnerabilities
  - Medical Software
featured_image: "/assets/images/ai-agents-security.webp"
featured_image_alt: "Schematic of the four-stage autonomous agent exploitation sequence against MONAI Label documented by Amazon Threat Intelligence"
featured: true
status: published
sources:
  - title: "Chinese-nexus actor's Cairn AI agents found a zero-day on their own"
    url: "https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/"
    publisher: "AWS Security Blog (Amazon Threat Intelligence)"
  - title: "Path traversal in datastore upload endpoints allows arbitrary file write (GHSA-qc22-rmgc-vg94)"
    url: "https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94"
    publisher: "Project MONAI / GitHub Security Advisories"
  - title: "CVE-2026-133968 Detail"
    url: "https://nvd.nist.gov/vuln/detail/CVE-2026-133968"
    publisher: "National Vulnerability Database (NIST)"
---

Between September 8 and September 10, 2026, a China-nexus threat actor ran an open-source autonomous penetration-testing framework called Cairn against university networks in East Asia. Because the operator left the Cairn control server exposed on the public internet without authentication, Amazon Threat Intelligence researchers were able to inspect the prompts, tool calls, and outputs from the campaign.

The logs, published by Amazon on November 20, 2026, showed something defenders had long modeled in exercises but rarely observed in confirmed operations: software agents locating and weaponizing a previously unknown zero-day vulnerability on their own.

## Inside the MONAI Label Exploitation Chain

The human operator gave Cairn a list of target IP addresses and a brief instruction: obtain shell access. From that prompt, the agents scanned exposed services and identified instances of MONAI Label, an open-source application maintained under Project MONAI for AI-assisted medical image annotation.

Within roughly 11 minutes of mapping the application's API, the agents identified an unpatched path traversal flaw in MONAI Label versions 0.8.5 and earlier, later tracked as `CVE-2026-133968` and advisory `GHSA-qc22-rmgc-vg94`.

According to the Project MONAI security advisory, the defect resided in two datastore endpoints:

- `PUT /datastore/image`, which accepted a caller-controlled `image` query parameter and passed it directly into `LocalDatastore.add_image()`.
- `PUT /datastore/label`, which constructed its destination path inside `LocalDatastore.save_label()` using the image identifier and label tag without path normalization checks.

Because `shutil.copy()` wrote uploaded payloads to the resulting filesystem path without verifying that the target remained inside the datastore directory, supplying traversal sequences such as `../../../` allowed an attacker to overwrite arbitrary files on the host. Worse, MONAI Label shipped with `MONAI_LABEL_AUTH_ENABLE=False` by default, meaning any reachable network client could invoke those endpoints without credentials.

After verifying the arbitrary file-write primitive, the Cairn agents planted a Python reverse shell hook to gain root-level command execution. At that point, the human operator intervened to configure a proxy tunnel from the compromised host toward a second university network running the same software. Amazon later coordinated with Project MONAI maintainers, who patched the datastore path checks in pull request `#1915` for release `0.8.6`, and notified affected institutions through government partners.

## Automation Versus Autonomy in Offensive Operations

Security teams have used automated scanners and scriptable exploit frameworks for decades. Language-model agents change the workflow by collapsing the gap between reconnaissance and custom exploit synthesis.

| Dimension | Traditional Scanner | AI-Assisted Operator | Autonomous Agent Loop |
|---|---|---|---|
| Target discovery | Fixed signature matching | Human-directed enumeration | Iterative API inspection |
| Unknown bugs | Missed without rules | Human writes proof of concept | Agent tests hypotheses directly |
| Iteration speed | Fast on known CVEs | Constrained by analyst hours | Minutes per exposed endpoint |
| Operational boundary | Pre-scripted checks | Human approves every payload | Operator sets high-level goal |

What happened in September sits between full machine independence and traditional human-led intrusion. The agents did not choose strategic targets, buy infrastructure, or establish lateral proxy tunnels across institutional boundaries on their own. Human operators still handled target selection and post-exploitation pivoting. Within the single-host discovery loop, however, the software replaced hours of manual source review and HTTP request crafting with an automated feedback cycle.

## Separating Verified Activity from Speculation

Amazon's report confirms that autonomous agents can find and exploit straightforward implementation flaws in exposed web APIs when source code or predictable endpoint conventions are available. It does not prove that current agents can independently defeat hardened enterprise environments, multi-factor authentication boundaries, or complex memory-corruption mitigations.

Two conditions made MONAI Label vulnerable to rapid automated exploitation: authentication was off by default, and the path traversal bug required no multi-step heap shaping or race-condition timing. In that narrow regime, automated agents behave like tireless junior researchers running continuous fuzzing and logic checks against every reachable service.

## Implications for Developers and Security Teams

For software maintainers, default-off authentication and missing path canonicalization remain high-severity failure modes. When an application exposes file upload or plugin endpoints on research or clinical networks, the time window between public exposure and automated discovery can shrink to minutes rather than months.

For defenders, monitoring needs to account for machine-speed probing against obscure or domain-specific open-source tools, not only widely tracked enterprise appliances. Patching `CVE-2026-133968` by upgrading MONAI Label to `0.8.6` or later, enabling `MONAI_LABEL_AUTH_ENABLE=True`, and keeping annotation servers off untrusted networks closes this specific exposure, while stricter filesystem path validation (`Path.resolve()` containment checks) removes the underlying bug class.
