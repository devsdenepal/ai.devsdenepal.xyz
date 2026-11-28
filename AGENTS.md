# AGENTS.md

## Project Identity

**Project:** DevsDenepal AI  
**Domain:** `ai.devsdenepal.xyz`  
**Type:** Independent AI news, research and analysis publication  
**Repository:** Dedicated repository, independent of `devsdenepal.xyz`

DevsDenepal AI is a technology publication focused on artificial intelligence, machine learning, AI research, infrastructure, products, security, policy and the broader implications of AI.

It must operate as an independent publication with its own visual identity, content architecture, navigation and editorial standards.

## 1. Core Principles

1. Build a static-first website.
2. Prefer Jekyll and structured content over a database-backed CMS.
3. Store editorial content in Markdown with YAML front matter or structured JSON where appropriate.
4. Keep the website fully compatible with GitHub repositories and Cloudflare Pages.
5. Avoid unnecessary dependencies, external services and proprietary infrastructure.
6. Ensure all content remains portable and editable without a proprietary CMS.
7. Prioritize performance, accessibility, maintainability and search visibility.
8. Never compromise editorial accuracy for publishing speed.

## 2. Technology Constraints

### Preferred stack

- Jekyll
- Ruby and Liquid
- Markdown for articles
- YAML front matter for article metadata
- JSON for reusable structured data where appropriate
- HTML and CSS
- JavaScript only when necessary
- GitHub for source control
- Cloudflare Pages for deployment

### Infrastructure

The project must be deployable through a GitHub-connected Cloudflare Pages project.

The expected workflow is:

1. Author edits content locally or through GitHub.
2. Changes are committed to the repository.
3. GitHub triggers the Cloudflare Pages build.
4. Cloudflare deploys the generated static website.

No runtime application server is required.

### Avoid

- WordPress and PHP.
- Mandatory third-party CMS platforms.
- Database dependencies.
- Unnecessary client-side frameworks.
- Heavy JavaScript bundles.
- Paid APIs required for basic website functionality.
- External services that create a single point of failure.

## 3. Repository Discipline

- Work only within the dedicated AI publication repository.
- Do not modify the root `devsdenepal.xyz` project.
- Do not modify other publication repositories.
- Do not introduce cross-project runtime dependencies.
- Keep the build reproducible.
- Never commit credentials, API keys or private tokens.
- Do not overwrite existing project files without inspecting their contents.
- Preserve established conventions unless the task explicitly requires restructuring.

## 4. Architecture Guidelines

Use a clear separation between:

- Layouts
- Components/includes
- Pages
- Article content
- Structured data
- Static assets
- Stylesheets
- Scripts
- Configuration

Article content must be independent of presentation.

A single article should be reusable across:

- Homepage feeds
- Latest news
- Category archives
- Article detail pages
- Related article sections
- Search results
- RSS feeds
- Sitemap generation

Avoid hardcoding article content into templates.

## 5. Editorial Standards

The publication must prioritize original, evidence-based technology journalism.

Every article should:

- Have an accurate and informative headline.
- Include a publication date.
- Include an author or editorial attribution.
- Identify its category and relevant tags.
- Link to primary sources where possible.
- Distinguish verified facts from claims and analysis.
- Provide enough context for readers unfamiliar with the topic.
- Explain the technical implications when relevant.
- Avoid unsupported predictions and sensationalism.
- Include an update date when materially revised.

### Source hierarchy

Prioritize:

1. Official technical documentation.
2. Original research papers and preprints.
3. Official company announcements.
4. Government and regulatory publications.
5. Reputable technology journalism.
6. Expert commentary and community discussions.

Secondary reporting must not be presented as independently verified primary evidence.

Never fabricate quotations, statistics, source URLs, research findings or announcements.

If a claim cannot be verified, qualify it or exclude it.

## 6. Content Quality

Do not generate generic AI filler.

Avoid:

- Repetitive introductions.
- Empty conclusions.
- Artificially inflated article length.
- Unsubstantiated claims.
- Keyword stuffing.
- Generic AI-generated stock imagery.
- Fake author identities or fabricated credentials.

Each article must provide genuine informational value.

## 7. Design Standards

The publication must have its own visual identity.

It must not simply copy the root personal website's design or another publication's appearance.

Design priorities:

- Strong editorial typography.
- Clear information hierarchy.
- Readable article layouts.
- Deliberate spacing.
- Consistent image treatment.
- Responsive layouts.
- Accessible contrast.
- Functional light and dark presentation if implemented.
- Minimal visual clutter.

Avoid generic AI startup landing-page aesthetics.

## 8. SEO and Discoverability

Implement:

- Unique page titles and descriptions.
- Canonical URLs.
- Open Graph metadata.
- Article structured data.
- Organization or publisher structured data where appropriate.
- XML sitemap.
- RSS feed.
- Semantic HTML.
- Descriptive image alt text.
- Clean URL structures.
- Internal article linking.
- Robots.txt.

Do not use misleading structured data or fabricate ratings, reviews or authorship.

## 9. Performance and Accessibility

- Optimize images.
- Avoid unnecessary scripts.
- Use semantic HTML.
- Provide keyboard-accessible navigation.
- Ensure meaningful focus states.
- Use responsive image sizing.
- Avoid layout shifts.
- Ensure content remains readable on mobile.
- Validate internal links and build output.

## 10. Development Workflow

For every assigned task:

1. Inspect the existing repository.
2. Read the applicable scope document.
3. Identify existing conventions and dependencies.
4. Implement only the requested scope.
5. Verify the Jekyll build.
6. Check responsive layouts and navigation.
7. Validate metadata and content rendering.
8. Check for broken links and missing assets.
9. Summarize changed files and verification results.
10. Commit completed work with a descriptive commit message.

Do not silently expand the scope.

Do not mark a task complete when required verification has failed.

## 11. Completion Reporting

Every completed task must report:

- Task identifier.
- Completion status.
- Files created.
- Files modified.
- Important implementation decisions.
- Build and verification results.
- Known limitations.
- Git commit hash, when committed.

## Final Principle

Build a credible, maintainable and independent AI publication.

The objective is not merely to create another AI-themed website. It is to establish a long-term editorial platform that can publish trustworthy technology reporting without relying on a proprietary CMS or fragile infrastructure.
