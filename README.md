# Creative Intelligence Pipeline — Architecture Case Study

## What this is

A delivered client engagement: a multi-vendor embedding stack combined with a marketing-frameworks layer that turns a competitor's public Meta ad library into a decision-grade creative strategy brief.

The pipeline ingests a competitor's full ad corpus via GetHookd API, enriches every ad with multimodal embeddings (Gemini Embedding 2, Twelve Labs Marengo 3.0) and Gemini Flash classification, scores each ad against a 12-pattern predictive engine validated against real performance data, clusters brand DNA via k-means + MMR diversification, and synthesizes the entire corpus through a two-stage Claude pipeline (Sonnet for forensic extraction, Opus for cross-corpus synthesis) coded against Schwartz, Whitman, Cialdini, and 5 Lightbulbs frameworks.

The output is a 10-section strategist's brief — the deliverable a senior creative consultant charges $5,000–$15,000 for and takes 1–2 weeks to produce — generated in approximately 2 hours of wall-clock time and ~$3 of API cost. Two brands have been processed end-to-end (n=448, n=50; total corpus 507 ads). The system supports 5 brand tenants (4 active, 1 paused) with per-brand clustering, generation rules, and pull tiers.

Build time: approximately 2 months. The cost compression achieved is 2,000–5,000×.

## Artifacts in this repository

**[`01-creative-intelligence-architecture.md`](01-creative-intelligence-architecture.md)** — Full technical architecture brief. Covers the end-to-end data flow, the three-vector embedding architecture (full ad, hook, copy), vector storage and drift monitoring, the marketing-frameworks layer, pattern detection engine, synthesis model split rationale, generation layer, multi-tenancy design, and an honest shipped-vs-pending-vs-experimental status table.

**[`02-case-study-beautybrand-a-visual-scan.md`](02-case-study-beautybrand-a-visual-scan.md)** — Sanitized case study showing the visual-embedding output layer. The standout finding: 51 video ad rows in the database collapse to approximately 14–15 underlying productions via Marengo cosine similarity. A 120-ad burst that appears as aggressive creative saturation resolves to 2 video assets running 14 ad IDs with copy variants and audience delivery splits. This distinction — creative production count vs. delivery operations — is only visible through temporal video embeddings.

**[`03-case-study-beautybrand-a-strategic-brief.md`](03-case-study-beautybrand-a-strategic-brief.md)** — Sanitized strategic brief showing the decision-grade synthesis output. Includes the executive summary, concrete test recommendations with zero-production-cost copy variants, live A/B test identification, archetype survivability scoring, production operations read, underinvestment lane analysis, transferable hook scaffolds, and anti-patterns extracted from the corpus.

---

Brand and product names anonymized; verbatim ad copy preserved as-is (sourced from public Meta Ad Library). Built by Igor Dviniatin — open to Forward Deployed Engineer / Solutions Engineer roles. Contact: igor@idvin.co, linkedin.com/in/igordvin.
