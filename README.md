# Creative Intelligence Pipeline — Case Study

> A delivered client engagement: a multi-vendor embedding stack + a marketing-frameworks layer that turns a competitor's public Meta ad library into a decision-grade creative strategy brief. Two brands processed end-to-end (n=448, n=50; 507 ads ingested, 498 analyzed after removing 9 out-of-category ads). As of May 2026, the multi-tenant architecture managed 4 active + 1 paused brand tenants and 1,087 ads, with 247 winner alerts dispatched in a single 24-hour cycle. Built solo for a paying operator over ~2 months.
>
> Output is a 10-section strategist's brief — the deliverable a senior creative strategist charges $5,000–$15,000 for and takes 1–2 weeks to produce. Pipeline produces it in ~2 hours of wall-clock time at ~$3 of API cost. Cost compression: **roughly 1,700–5,000×, on API cost alone**.

> **Standard text-based ad spy tools report 51 distinct ads; temporal video embeddings reveal 14–15 underlying productions. That gap is the entire moat.**

---

## Two ways to read this repo

This repository serves two audiences. Both reach the same files, in different orders.

### 👉 If you operate an ecommerce brand

You want to know what the deliverable looks like, what it diagnoses that nothing else does, and what you'd pay for if you ran this against your category.

1. **[`03-case-study-beautybrand-a-strategic-brief.md`](03-case-study-beautybrand-a-strategic-brief.md)** — the actual deliverable. Free Money tests, transferable hook scaffolds, underinvestment lanes, live A/B test detection, anti-patterns.
2. **[`02-case-study-beautybrand-a-visual-scan.md`](02-case-study-beautybrand-a-visual-scan.md)** — the visual-embedding analysis that powers it. 51 ad rows → 14–15 productions. This is what your current ad-spy tool cannot see.
3. **[`01-creative-intelligence-architecture.md`](01-creative-intelligence-architecture.md)** §11.5 — competitive matrix vs. AdSpy / Foreplay / MagicBrief / Memorable AI.
4. **[`04-roadmap.md`](04-roadmap.md)** §1 — the Funnel Coherence Score × CRO compound-risk matrix. The reason you wouldn't pay for an ad-spy tool and a CRO audit under two separate engagements.

### 👉 If you're an engineering hiring manager (FDE / Solutions Engineer / Solutions Architect)

You want to evaluate systems judgment: cross-vendor integration, production data hygiene, eval discipline, honest scoping of shipped vs. designed work.

1. **[`01-creative-intelligence-architecture.md`](01-creative-intelligence-architecture.md)** — full architecture brief. Three-vector embedding separation, HNSW tuning, Sonnet/Opus model routing with explicit when-not-to-use, drift-monitoring discipline (recall@10 vs. 49-pair benchmark), production-data-hygiene engineering challenges encountered during build (§3.5), the pattern detection engine's validated lift table (§6, §6.5), and the §11 honest read on what's hard.
2. **[`02-case-study-beautybrand-a-visual-scan.md`](02-case-study-beautybrand-a-visual-scan.md)** — output of the multimodal embedding stack. Live A/B test detection at 1.000 cosine similarity. Production count vs. delivery operations distinction.
3. **[`03-case-study-beautybrand-a-strategic-brief.md`](03-case-study-beautybrand-a-strategic-brief.md)** — downstream synthesis quality. What the two-stage LLM (Sonnet for forensic JSON extraction, Opus for cross-corpus reasoning) actually produces.
4. **[`04-roadmap.md`](04-roadmap.md)** — what's designed but not built. Cross-DB FCS × CRO integration as the headline item. Tagged status markers (✅ partial / 🟡 designed / 🔴 not started) on every item. This file is the honesty filter.

---

## What this repo is meant to prove about the builder

- **Cross-system integration under real constraints.** Two embedding spaces populated (768d Gemini text+multimodal, 512d Marengo video) and two more designed but not yet populated (1024d Voyage image, 1024d Cohere LP). The cross-database landing-page integration is about 20% built, with the Postgres FDW vs. ETL trade-off worked through in `04-roadmap.md` §1.
- **Production data hygiene as engineering work, not architecture work.** Orphaned foreign keys, storage layout mismatches between Drive and Supabase, embedding-text drift triggers, dead indexes — surfaced in production and closed with constraints, triggers, and validation checks. The architecture diagram doesn't show this layer; the system wouldn't be operator-trustworthy without it. See §3.5 of `01`.
- **Eval discipline.** Embedding-drift monitoring with weekly recall@10 measurements against a 49-pair hand-curated benchmark, plus an `INSUFFICIENT_EVIDENCE` discipline at the LLM-extraction layer that prevents the brief from being confident-but-wrong.
- **Cost engineering at useful scale.** Sonnet/Opus model split for ~10× cost reduction with no measurable quality loss. Honest discussion of when *not* to use the split (corpora < ~50 ads).
- **Multi-tenant productization.** 5 brand tenants in schema, per-tenant clustering and generation rules, tier-based pull cadence (`full_pull / daily_delta / weekly_sweep / paused`). The same engine that scores competitor ads runs inward as pre-launch QA on a brand's own drafts.

---

## Later work: testing ad signals against real orders

*June–November 2026, a direct-to-consumer supplement brand. Separate engagement and dataset from the case study above. Client anonymized.*

**Scale:** about 6,800 unique ads collected and analyzed: 4,011 from the brand's own accounts and about 2,800 from competitors. Detailed visual analysis covered 623 images.

- **Click-through rate did not predict winners.** Of 178 ads with at least $300 in spend, 59 had a clear good or bad outcome and a clean start date. The good and bad ads had nearly the same click-through rate (3.4% vs. 3.5%).
- **Cost per checkout started was the best early signal.** Over an ad's first three days it separated good from bad at 0.78 (0.5 is a coin flip, 1.0 is perfect). As a single pass/fail rule it reached only 67% balanced accuracy, so it flags ads for review and does not kill them.
- **No single visual feature reliably picked winners.** Across 623 ad images, none held up after controlling for campaign, ad set and launch date.
- **Platform-reported purchases ran 1.3× observed orders.** On 18 of the good ads, Meta reported 1,119 purchases against 851 orders in the site's own tracking.
- **Remaking a winner did worse than testing new concepts.** Among funded cold-audience images, 5 of 13 remakes lost, against 8 of 65 other concepts.

These are observational results from one brand, not controlled experiments.

---

## Honest economics

| Item | Cost per brand-run |
|---|---|
| Total API spend | ~$3 |
| Wall-clock time | ~2 hours |
| Build time | ~2 months solo |
| Baseline (senior strategist) | $5K–$15K / 1–2 weeks |
| **Cost compression (API cost only)** | **~1,700–5,000×** |

Full breakdown in [`01-creative-intelligence-architecture.md`](01-creative-intelligence-architecture.md) §12.

---

## Sanitization note

Brand and product names anonymized — `[BeautyBrand-A]` is the client's primary brand competitor, `[BeautyBrand-B]` is a secondary brand. Verbatim ad copy preserved as-is (sourced from the public Meta Ad Library). Supabase project identifiers and the sibling landing-page-corpus repository name are redacted.

---

## Contact

Built by **Igor Dviniatin** — open to **Forward Deployed Engineer / Solutions Engineer / Solutions Architect / Implementation Engineer** roles, and selective implementation contracts.

📧 igor@idvin.co
🔗 linkedin.com/in/igordvin
