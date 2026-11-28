# Scope — DevsDenepal AI Initial Release

## Project Information

| Field | Value |
|---|---|
| Project | DevsDenepal AI |
| Domain | `ai.devsdenepal.xyz` |
| Release | Initial Release |
| Type | AI News and Research Publication |
| Architecture | Static-first |
| Framework | Jekyll |
| Content | Markdown + YAML / JSON |
| Source Control | Dedicated GitHub repository |
| Hosting | Cloudflare Pages |

## 1. Objective

Establish an independent AI publication under `ai.devsdenepal.xyz`.

The website will cover artificial intelligence developments, research, infrastructure, security, products, policy and industry developments.

The initial release must establish:

- A recognizable editorial identity.
- A complete and functional publication website.
- A reusable article publishing system.
- A structured content architecture.
- Four initial editorial stories.
- Search-engine discoverability.
- Automated GitHub-to-Cloudflare Pages deployment.

This is an independent publication. It must not depend on the root website's runtime, repository or deployment.

## 2. Architecture

Use Jekyll to generate a static website.

### Content architecture

Prefer Jekyll's native content collections and Markdown files with YAML front matter for articles.

Use JSON files for reusable structured data where appropriate, such as navigation, editorial configuration or external data.

Do not create a custom database or API for the initial release.

### Expected repository structure

```text
ai-publication/
├── _config.yml
├── _data/
│   ├── navigation.yml
│   ├── categories.yml
│   └── site.json
├── _includes/
│   ├── header.html
│   ├── footer.html
│   ├── article-card.html
│   ├── newsletter.html
│   └── metadata.html
├── _layouts/
│   ├── default.html
│   ├── home.html
│   ├── article.html
│   ├── category.html
│   └── page.html
├── _posts/
│   ├── 2026-11-28-ai-agents-cybersecurity.md
│   ├── 2026-11-28-ai-chip-access-race.md
│   ├── 2026-11-28-ai-development-limits.md
│   └── 2026-11-28-ai-infrastructure-energy.md
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
├── categories/
├── pages/
├── index.html
├── about.md
├── contact.md
├── robots.txt
├── feed.xml
├── sitemap.xml
├── Gemfile
├── AGENTS.md
└── scope.md
```

This is a proposed structure. Adjust it when necessary to follow Jekyll conventions, but preserve the separation of content, presentation and configuration.

## 3. Editorial Identity

### Publication positioning

**Artificial intelligence, examined.**

DevsDenepal AI covers the technology behind AI, the people and organizations building it, the infrastructure powering it and the consequences of its adoption.

### Coverage areas

1. AI News — company announcements, product releases and industry developments.
2. AI Research — papers, model architectures, benchmarks and scientific developments.
3. AI Engineering — implementation, tools, infrastructure and developer workflows.
4. AI Security — vulnerabilities, model safety, adversarial attacks and cybersecurity.
5. AI Business — companies, funding, competition and market developments.
6. AI Policy — regulation, governance, international competition and public policy.

Categories should be reusable across article listings and archive pages.

## 4. Website Pages

### Homepage

Create an editorial homepage with:

- Publication header and navigation.
- Main featured story.
- Secondary featured stories.
- Latest news feed.
- Research and engineering sections.
- Category-based content sections.
- Article cards with publication dates.
- Footer with publication information and useful links.

The homepage must prioritize actual editorial content rather than promotional marketing.

### Article page

Every article must have:

- Headline.
- Short description or standfirst.
- Author/editorial attribution.
- Publication date.
- Updated date when applicable.
- Category.
- Reading time.
- Featured image.
- Article body.
- Source references.
- Related stories.
- Social sharing metadata.

### Category pages

Create category archive pages that automatically list relevant published articles.

### About page

Explain the publication's editorial purpose, coverage areas and sourcing standards.

Do not invent an organization, team or author credentials.

### Contact page

Provide a basic editorial contact method. Do not invent email addresses. Use a configurable placeholder until an actual contact address is provided.

## 5. Initial Editorial Content

Publish four launch stories.

These are editorial assignments, not permission to invent or assume facts. Each story must be independently researched and verified before publication.

### Article 1 — AI Agents and Cybersecurity

**Working headline:** AI Agents Are Changing the Economics of Cyberattacks

Coverage:

- Investigate the reported autonomous-agent cyber campaign involving medical-imaging software.
- Examine the reported vulnerability discovery and exploitation chain.
- Explain how AI agents can automate reconnaissance and vulnerability exploitation.
- Discuss the difference between AI-assisted attacks and autonomous attacks.
- Explain implications for security teams and software developers.

Research requirements:

- Verify the original AWS Security Blog report.
- Identify the affected software and the exact vulnerability details.
- Verify the reported timeline and capabilities.
- Distinguish demonstrated activity from broader speculation.

### Article 2 — The Global AI Chip Race

**Working headline:** The AI Race Is Becoming a Battle for Computing Power

Coverage:

- Examine restrictions affecting access to advanced AI chips.
- Investigate the reported impact on Chinese AI developers.
- Explain why advanced GPUs and computing infrastructure matter.
- Explore model optimization and distillation as potential responses to compute constraints.
- Analyze the implications for global AI competition.

Research requirements:

- Verify the reported restrictions and affected companies.
- Use primary government and company sources wherever possible.
- Distinguish actual restrictions from anticipated consequences.
- Explain technical concepts accurately.

### Article 3 — AI Development Limits and Governance

**Working headline:** Should AI Companies Agree on Limits to Their Own Models?

Coverage:

- Examine the proposal for shared capability limits.
- Investigate the role of OpenAI leadership in the discussion.
- Explain perplexity and its relevance to language-model evaluation.
- Discuss the technical and practical limitations of shared capability thresholds.
- Examine voluntary industry standards versus regulation.

Research requirements:

- Locate the original proposal or primary statement.
- Verify the people involved and their positions.
- Explain the measurement methodology accurately.
- Include reasonable arguments both for and against the proposal.

### Article 4 — AI Infrastructure and Energy

**Working headline:** The Hidden Infrastructure Cost Behind the AI Boom

Coverage:

- Examine AI data-centre electricity demand.
- Investigate the infrastructure required to operate large AI systems.
- Explore local opposition and public concerns about data-centre expansion.
- Discuss cooling, power supply, grid capacity and environmental considerations.
- Explain the economic trade-offs behind AI infrastructure investment.

Research requirements:

- Use credible energy and infrastructure data.
- Distinguish projections from measured consumption.
- Include geographical context for every statistic.
- Avoid presenting all data centres as having identical energy profiles.

## 6. Article Content Schema

Use consistent front matter across all articles.

Example:

```yaml
---
layout: article
title: "AI Agents Are Changing the Economics of Cyberattacks"
description: "An examination of autonomous AI agents, cybersecurity and the changing nature of vulnerability exploitation."
date: 2026-11-28
updated:
author: "DevsDenepal AI Editorial"
category: "AI Security"
tags:
  - AI Agents
  - Cybersecurity
  - AI Research
featured_image: "/assets/images/ai-agents-security.webp"
featured_image_alt: "Visual representation of autonomous AI agents and cybersecurity infrastructure"
featured: true
status: published
sources:
  - title: "Primary source title"
    url: "https://example.com/"
    publisher: "Source publisher"
---
```

The example is a schema demonstration, not a verified article or source list.

Requirements:

- Validate required metadata.
- Use real source URLs.
- Never publish example URLs.
- Do not use future publication dates.
- Do not claim an article is updated when no substantive update has occurred.
- Ensure article URLs remain stable.

## 7. Visual Design

Develop an original visual identity for DevsDenepal AI.

The design should feel like a serious technology and research publication.

### Design direction

- Editorial rather than promotional.
- Strong typography.
- Clear information hierarchy.
- Distinctive article cards.
- Consistent spacing and layout rhythm.
- Restrained use of color.
- Strong reading experience.
- Responsive desktop and mobile layouts.

Avoid:

- Generic AI startup landing pages.
- Excessive gradients and glowing effects.
- Random decorative icons.
- Overused AI-generated illustrations.
- Repetitive card layouts.
- Unnecessary animation.

### Design deliverables

- Brand color system.
- Typography system.
- Header and navigation.
- Homepage layout.
- Article card component.
- Featured article component.
- Article reading layout.
- Category archive layout.
- Footer.
- Mobile navigation.

## 8. SEO and Distribution

Implement:

- Unique page titles and meta descriptions.
- Canonical URLs.
- Open Graph tags.
- Article structured data.
- Publisher structured data.
- XML sitemap.
- RSS feed.
- Robots.txt.
- Semantic heading hierarchy.
- Descriptive image alt attributes.
- Internal linking between related articles.

Ensure the site can be indexed independently at `ai.devsdenepal.xyz`.

## 9. Performance and Accessibility

- Static HTML output.
- Optimized images.
- Responsive image handling.
- Minimal JavaScript.
- No unnecessary third-party scripts.
- Accessible navigation.
- Keyboard support.
- Visible focus indicators.
- Adequate color contrast.
- Mobile-friendly article typography.
- Avoid cumulative layout shifts.

## 10. Deployment

Deploy through Cloudflare Pages using the dedicated GitHub repository.

Requirements:

- Connect the dedicated repository.
- Configure the Jekyll build environment.
- Verify the production build.
- Configure `ai.devsdenepal.xyz` as a custom domain.
- Verify HTTPS.
- Verify redirects and canonical URLs.
- Verify RSS and sitemap availability.

Do not change the root domain's existing Cloudflare Pages project or deployment.

## 11. Out of Scope

The initial release does not include:

- WordPress.
- A database-backed CMS.
- User registration.
- User comments.
- Paid subscriptions.
- Membership functionality.
- Custom editorial dashboards.
- AI-generated automated publishing.
- Mandatory newsletter infrastructure.
- External search services.
- Multi-publication content synchronization.
- Complex personalization.

These may be evaluated as future enhancements.

## 12. Verification Checklist

### Architecture
- [ ] Jekyll builds successfully.
- [ ] Content is independent of presentation.
- [ ] Article metadata is consistent.
- [ ] No unnecessary backend dependency exists.

### Website
- [ ] Homepage works.
- [ ] Article pages work.
- [ ] Category archives work.
- [ ] About page works.
- [ ] Contact page works.
- [ ] Mobile navigation works.
- [ ] Responsive layouts are verified.

### Editorial
- [ ] Four initial articles are researched.
- [ ] Primary sources are checked.
- [ ] All factual claims are supported.
- [ ] Publication dates are accurate.
- [ ] Source links work.
- [ ] No fabricated claims or citations exist.

### SEO
- [ ] Metadata is generated.
- [ ] Canonical URLs are correct.
- [ ] Sitemap works.
- [ ] RSS feed works.
- [ ] Structured data validates.

### Deployment
- [ ] GitHub integration works.
- [ ] Cloudflare Pages build succeeds.
- [ ] Custom domain works.
- [ ] HTTPS works.
- [ ] Root website remains unaffected.

## 13. Completion Criteria

The initial release is complete only when:

1. The independent Jekyll website is functional.
2. The visual identity is established.
3. All required pages are implemented.
4. The four initial stories are published after factual verification.
5. SEO and distribution infrastructure works.
6. Production deployment succeeds.
7. The custom subdomain works over HTTPS.
8. The implementation is documented and committed.

**Final deliverable:** A functioning, independently deployable AI publication ready for continued editorial publishing.
