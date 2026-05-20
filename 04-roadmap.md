---
type: portfolio-roadmap
created: 2026-05-20
revision: 1
tags: [portfolio, fde-evidence, roadmap, designed-not-built]
---

# Creative Intelligence Pipeline — Roadmap

> **Everything in this file is designed, partially built, or not yet started.** Listed because hiring managers and operators routinely ask "what's next" and the honest answer is that the architecture is portable but the specific extensions below are either unstarted or only partially wired.
>
> Each item is tagged:
> - ✅ — partially shipped (some real implementation exists in production)
> - 🟡 — designed, not built (architecture is specified; no code yet)
> - 🔴 — not started (architectural sketch only)
>
> Build estimates assume the current solo-operator pace and stand-alone scope. None of these are claims about shipped functionality.

---

## 1. 🟡 ~20% built — Funnel Coherence Score × CRO Compound-Risk Matrix

The single highest-novelty piece of architecture in the system. The cross-system integration story.

### The problem

"Great hook, dead landing page" is the most common direct-response diagnosis and the hardest to prove with a single tool. Ad-spy tools see ads. CRO tools see pages. Neither produces a compound risk score that distinguishes whether the leak is upstream, downstream, both, or neither — and prescribes a different fix for each case.

### What exists today

A sibling scraping project (referred to here as **"the landing-page corpus"**) has independently captured:

- 120 funnels / 6,119 pages / 97 domains
- Playwright + accessibility snapshot + per-section screenshots + defuddle markdown extraction
- A 6-criterion structural CRO rubric (Layer 1, binary)
- 24 cognitive-bias DOM detectors with execution scoring (Layer 2)
- 4 sequencing-pattern classifications (DTC supplement, gadget, advertorial→PDP, listicle)

Sibling Postgres stack on a different host (Mac Studio via Tailscale). Daily triage 2am, queue build 3am, extract every 6h.

**The cross-DB join is operational on a subset of ads where `landing_page` is set.** Remaining landing-page backfill (Cohere Embed v4 + Voyage Multimodal 3 on the full 6,119-page corpus) is paused on compute budget. That's the gap between "20% built" and "shipped."

### The integration design

Three SQL blocks (real shape, sanitized):

**(a) Cross-DB join — Postgres FDW or daily ETL into the ad-intelligence Supabase**

```sql
SELECT a.id, a.landing_page, p.id AS lp_page_id, p.cro_score
FROM ad_intel.ads a
LEFT JOIN landing_page_corpus.pages p ON p.url = a.landing_page;
```

Expected hit rate: 50–80% day one on the operator-owned brands. URLs where `lp_page_id IS NULL` are pushed into the existing scrape queue — no duplicate scraping infrastructure.

**(b) Schema addition on the pages table — three vector columns**

```sql
ALTER TABLE landing_page_corpus.pages
  ADD COLUMN text_embedding   vector(1024),  -- Cohere Embed v4 over defuddle markdown
  ADD COLUMN visual_embedding vector(1024),  -- Voyage Multimodal 3 over hero screenshot
  ADD COLUMN embeddings_computed_at TIMESTAMPTZ;
```

**(c) FCS update — cosine on text + visual embeddings → composite score per ad**

```sql
UPDATE ad_intel.ads a
SET
  fc_text      = 1 - (a.embedding      <=> p.text_embedding),
  fc_visual    = 1 - (a.embedding_1024 <=> p.visual_embedding),
  fc_composite = 0.5 * fc_text + 0.4 * fc_visual + 0.1 * fc_offer,
  fc_computed_at = NOW()
FROM landing_page_corpus.pages p
WHERE p.url = a.landing_page
  AND p.text_embedding IS NOT NULL;
```

No Playwright wiring. No screenshot pipeline. No new scraping cron. Embedding + join only.

### The Compound CPA-Risk Matrix

| FCS | CRO Score | Diagnosis | Action |
|---|---|---|---|
| High (≥0.85) | High (5+/6) | Healthy funnel | Protect — model the structure |
| High (≥0.85) | Low (≤3/6) | Ad ↔ LP aligned but LP structurally weak | **Fix the LP — ad is doing its job** |
| Low (≤0.55) | High (5+/6) | LP is good but ad doesn't deliver promise | **Kill the ad or rebuild it for this LP** |
| Low (≤0.55) | Low (≤3/6) | Double leak | **Pause immediately, full funnel rebuild** |

The 2×2 differentiates whether the leak is upstream, downstream, both, or neither — and prescribes a different fix for each. **No competing tool produces this matrix.**

Thresholds shown above are heuristic starting points. With an operator-owned brand's data layer in place, FCS gets empirically calibrated against actual CPA via decile bucketing and bootstrap CI — replacing the heuristic 0.85/0.55 cutoffs with empirically derived ones specific to vertical.

### Bonus: PLFS profile per ad

The landing-page corpus already maps every page to which of 24 cognitive biases are firing and how well each is executed (1–5 scale).

For every ad in the strategist's brief, surface the corresponding LP's PLFS profile:

> *"The 91-score Busy Moms TOF asset points to LP X. LP X has strong execution on Anchoring (5/5) and Social Proof (5/5) but weak execution on Endowment (1/5) and missing Risk Reversal entirely. Ad promises insider-mom community framing; LP fails to make the prospect feel ownership. Recommend: rebuild LP hero with 'Your protocol' framing + add 90-day guarantee block."*

Not "ad spy with predictions." **"Ad spy + LP CRO audit + funnel coherence in one deliverable."** Effectively folds two consulting engagements into one.

### For operators

This is the reason you wouldn't pay for ad-spy and a CRO audit separately. The compound matrix tells you which side to fix and how — a diagnosis no single tool produces today. Industry-benchmark context is built in: a brand's LP can be scored against the supplements-vertical average from the 6,119-page corpus.

### For engineers

This is what cross-system integration looks like for a Forward Deployed Engineer:

- Two Postgres databases on different hosts, two embedding spaces (1024d Cohere text vs 1024d Voyage multimodal), two different scraping cadences
- A federation-vs-ETL tradeoff to resolve (Postgres FDW for freshness vs nightly ETL for query simplicity — decision driven by data-freshness needs of the FCS use case)
- URL-normalization edge cases (UTM stripping, trailing slash, query params) that affect join hit rate
- A join that produces a diagnostic no single system could

### Build to finish

- ~5 days of focused work
- ~$9 in API costs (Cohere ~$6 + Voyage ~$3 for backfill on 6,119 pages)
- Per-brand-run incremental cost going forward: ~$0.10 (just embedding new LPs)

---

## 2. 🟡 Autonomous winner-detection → generation loop

Currently the generation layer is on-demand only. The autonomous loop would be:

1. Daily cron detects new winners via `v_winner_candidates`
2. MMR-retrieve diverse anchor ads from the pattern engine
3. AAA-method LLM call (one-variable-change rule)
4. Write to a new `generated_ads` table
5. LLM-as-judge eval against `generation_rules` for structural validity
6. Discord/Notion endpoint for human-in-the-loop final approval

**Build estimate:** ~1 week. ~$6 amortized cost for 41 current winners × 3 variants each.

---

## 3. 🔴 Meta CAPI / sGTM signal integration

Explicit value-based-bidding extension. Server-side conversion APIs, signal-quality auditing, match-rate diagnostics. Surfaces the gap that brands running on Meta + Google Ads have today: their bid algorithms optimize against pixel-fired conversions, not revenue or LTV — leaving signal quality unmeasured.

The pipeline already produces predicted-LTV signals per creative; this extension would push those signals into Meta CAPI / sGTM as bid inputs.

**Build estimate:** 2–3 weeks. Depends on customer-account access.

---

## 4. ✅ Partially built — Multi-armed bandit + closed-loop reward via webhook

A Thompson Sampling MAB is running on an operator-owned brand with reward latency in hours (via direct database webhook on conversion events). What's not done: the posterior-feedback loop into the pattern engine.

The full design: once an arm reaches 95% probability of optimal, terminal posterior distributions push back into the pattern detection engine, updating global pattern lift tables. Next generation cycle initiates against the updated priors.

**Build to finish:** ~1 week of wiring + verification.

---

## 5. 🟡 Image-side parity

The text and video sides of the pipeline have ~100% embedding coverage. The image side does not.

- Voyage Multimodal 3 API key — unblocks `embedding_1024` on 126 image ads + 307 NULL-type ads
- n8n `binaryMode=memory` env flag fix — unlocks `visual_description / talent / color / shot_style` on all 507 ads
- Gemini OCR re-pass for structured `on_screen_text` (`primary_headline / body_copy / cta_button / trust_badges / reading_order_list` with `spatial_position + font_style + color_hex`)
- 5 image-only patterns added to the pattern engine: `discount_badge_red_diagonal`, `before_after_split_screen`, `five_star_overlay`, `centered_packshot_white_bg`, `lifestyle_in_use`

**Build estimate:** ~5–7 days. ~$1/brand-run incremental cost.

---

## 6. 🟡 Cohere Rerank v3 cross-encoder

A cross-encoder rerank stage on the top-100 retrieval candidates from the BM25 + vector RRF hybrid. Precision boost on the candidate set that feeds the strategist's brief.

**Build estimate:** ~1 day. ~$50/month at scale.

---

## 7. 🔴 Brand LoRA pipeline

For visual fidelity in generation. Once a brand reaches ~20 ads with consistent visual identity, a custom LoRA model is trained on the brand DNA clusters. Inference cost drops to ~$0.50/generated ad with brand-consistent visuals.

**Designed only.** No implementation work yet.

**Build estimate:** ~2 weeks. ~$50 training + ~$0.50/inference.

---

## 8. 🔴 Cross-channel expansion

The architecture is channel-agnostic by design — pattern catalog and embedding spaces are vertical/channel-namespaced. Specific channel extensions are unstarted:

- **TikTok** — `hook_timing_seconds` (3s→1s window), audio fingerprinting for trending sound detection, organic + paid + Shop signal fusion
- **YouTube** — three distinct embedding strategies for long-form, Shorts, and pre-roll formats
- **Google Ads** — search-intent vs creative parity scoring on Performance Max and Demand Gen
- **Retail media** (Amazon, Walmart, Target, Instacart) — flagged in deep-research as the largest underserved adjacent vertical

---

## 9. 🔴 B2B / LinkedIn paid + ABM extension

Architectural shift documented but unbuilt:

- Optimization metric changes from CPA → cost-per-MQL → cost-per-SQL → cost-per-opportunity → ACV
- Sales-cycle latency (months not days) requires a longer BHM update cadence
- Multi-persona pattern detection (Champion / Economic Buyer / IT Approver)
- Adjacent platforms to integrate or compete with: Crayon, Klue, Kompyte (B2B competitive intel); Common Room, Clay, Apollo (signal aggregation); Gong, Chorus (sales-call intelligence)

---

*Tagging discipline: any roadmap claim that surfaces in the main case-study files is explicitly labeled `[ROADMAP]` and points back to its section here. The split between "shipped" and "designed" is the single most important honesty signal in this portfolio.*
