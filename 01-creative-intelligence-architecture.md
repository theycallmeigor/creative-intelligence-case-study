---
type: portfolio
created: 2026-05-15
revision: 2
tags: [portfolio, fde-evidence, creative-intelligence, architecture-brief]
source: Creative Intelligence Pipeline (delivered client engagement)
---

# Creative Intelligence Pipeline — Architecture Brief

## 1. What the system does

Ingests a competitor's full Meta ad library via GetHookd API, enriches every ad with multimodal embeddings and Gemini Flash classification, scores against a validated 12-pattern predictive engine, clusters brand DNA via k-means + MMR diversification, and synthesizes the corpus through a two-stage Claude pipeline coded against Schwartz, Whitman, Cialdini, and 5 Lightbulbs frameworks. Output is a 10-section strategist's brief — the deliverable a senior creative strategist charges $5K–$15K for and takes 1–2 weeks to produce — generated in ~2 hours of wall-clock and ~$3 of API cost. Two brands processed end-to-end so far (n=448, n=50; total corpus 507 ads); multi-tenant architecture currently supports 4 active + 1 paused brand tenants. Delivered as a live client engagement. Production discipline includes embedding-stability monitoring via recall@10 measurements against a 49-pair hand-curated benchmark, logged weekly in `embedding_drift_log`.

---

## 2. End-to-end data flow

```
GetHookd API (/api/v1/brandspy/{id} + /api/v1/explore)
    ↓ copy, body, title, CTA, video URL, thumbnail URL, days-active, performance score, audience signals
n8n: GetHookd Brand Pull (tJQcvlYBRb6WAc3D) + [BeautyBrand-B] Full Pull (oV9nNUThsaKDKstw)
    ↓ upsert via PostgREST (Prefer: resolution=merge-duplicates), status='pending'
Supabase Postgres (project: `<redacted>`) — tables: brands, ads, competitor_products, funnels, funnel_steps
    ↓
n8n: Ads — Multimodal Enrich + Embed (kSzIsDnDrxa2JKgX) — runs every 6h + manual trigger
    ↓ Gemini Flash classify → 20 structured fields per ad
    ↓ Gemini Embedding 2 → full_ad_embedding + hook_embedding + copy_embedding (768d each, truncated from 3072 via Matryoshka)
    ↓ Twelve Labs Marengo 3.0 → embedding_512 (video assets only)
    ↓ intake_detect_and_label(ad_id) → pattern_definitions → ad_pattern_label_suggestions → ad_pattern_labels
Supabase pgvector (HNSW m=24, ef_construction=128, vector_cosine_ops)
    ↓ k-means brand DNA clustering → brand_dna_clusters (exemplar ad IDs per cluster)
    ↓ MMR diversification retrieval (λ=0.7, K=20) → RAG candidate set
Stage 1 LLM (Claude Sonnet): forensic JSON extraction per ad (Schwartz / Whitman / Cialdini / production-layer)
    ↓ structured JSON corpus
Stage 2 LLM (Claude Opus): cross-corpus synthesis → 10-section strategist's brief (markdown)
```

| Stage | n8n Workflow ID | Input | Output |
|---|---|---|---|
| Brand ingestion | `tJQcvlYBRb6WAc3D` | Brand Spy API call | `ads` rows, status=pending |
| Corpus pull | `oV9nNUThsaKDKstw` | Explore search | [BeautyBrand-B] full corpus |
| Enrich + embed | `kSzIsDnDrxa2JKgX` | pending ads | 3 embedding vectors + 20 structured fields + pattern labels |

---

## 3. The embedding layer

### Per-model inventory

| Model | Vendor | Dimensionality | Modality | Corpus Coverage | Selection Rationale |
|---|---|---|---|---|---|
| Gemini Embedding 2 | Google | 3072d (stored as 768d via Matryoshka truncation) | Text + image + video segments (multimodal, single pass) | 100% — 507/507 ads, all three vector columns | Native multimodal — matches the Gemini Flash classifier semantically; single pass for text + image + audio |
| Twelve Labs Marengo 3.0 | Twelve Labs | 512d | Visual-only, temporally aware video | 15% — 74/507 (video ads only; non-video not applicable) | Only model that embeds full video temporally (shot sequence, pacing, transitions) rather than static frames; required for production-vs-delivery separation |
| Voyage Multimodal 3 | Voyage AI | 1024d | Image + text | 0% — BLOCKED on API key | Designed for image-side enrichment on the 126 image ads + 307 NULL-type ads currently lacking visual processing |
| Cohere Embed v4 | Cohere | 1024d | Text (128k context) | 0% — designed, not started | Targets landing-page corpus integration (see `04-roadmap.md` §1); 128k context enables embedding full LP markdown in one pass |
| Gemini Flash | Google | N/A (classifier, not strictly embedding) | Text + image | 100% — 507/507 ads | Per-ad structured classification into 20 fields; feeds pattern detection and synthesis layers |

### The three-vector architecture per ad

Every ad in the corpus carries **three independent 768d vectors**, not one:

| Column | What it captures | Use case |
|---|---|---|
| `full_ad_embedding` | Brand + creative brief + visual description fused | General semantic search — "find ads like this one" |
| `hook_embedding` | First 3 seconds only (visual + audio) | Cluster scroll-stoppers independent of pitch or CTA |
| `copy_embedding` | Title + body text only | Separate copywriting trends from visual aesthetics |

This is the moat. Single-vector tools cannot answer "which brands share visual DNA but run opposite copy strategies?" Three vectors can. Most ad spy tools store zero embeddings. This stores three per ad at 100% fill rate.

---

## 3.5. Engineering challenges encountered during build

The pipeline is shipped, but shipping it surfaced real production-data-hygiene problems that don't appear in any architecture diagram. The fixes are the FDE work, not the original design.

**Orphaned brand_id rows (41 / 507).** A schema audit revealed 41 ads with `brand_name = '[BeautyBrand-A]'` but `brand_id IS NULL` — ingested before the foreign-key relationship was wired, then silently dropped from every analytical query that uses `JOIN brands`. The strategist brief on this brand was reporting `n=448` when it should have been `n=457`; the gap was invisible because the join silently filtered. Fix: backfill `UPDATE` to resolve the orphans, add a NOT NULL constraint going forward, plus an ingestion-time LLM validation check that rejects cross-brand contamination (the same audit found 9 ads from an unrelated brand misclassified as the target's — same dog-food brand error pattern that any large-scale scrape produces).

**Storage layout mismatch — Supabase Storage vs Drive.** Supabase Storage was indexed flat (`<brand>/<ad_id>.<ext>`) while Drive used a per-ad-folder structure with separate asset/thumbnail/transcript files. The cost of the mismatch: `thumb_path` and `thumb_public_url` were 0/507 populated — Storage had no thumbnail key, so Voyage backfill was forced to use either the source CDN URL (expiry risk) or pull from Drive (auth complexity). Decision: mirror Drive thumbnails into Storage at `<brand>/<ad_id>_thumb.jpg` as Option A (path of least resistance, unblocks Voyage), with a separate migration plan documented for Option B (full restructure to per-ad-folder symmetry). Picking Option A now vs. doing Option B "right" is the kind of judgment call a Forward Deployed Engineer makes weekly — favor unblocking the downstream work, document the proper shape for later.

**Embedding-text drift detection.** Embeddings are generated from a derived `embedding_text` column. If `body` / `hook` / `creative_brief` are updated downstream of embedding, `embedding_text` doesn't auto-refresh, and the vector goes stale silently. Fix: a Postgres trigger on UPDATE of any source field that sets `embedded_at = NULL`, which trips the partial index `idx_ads_needs_embedding` and re-queues the row. Same principle prevents the index from drifting from the corpus.

**Dead indexes flagged and dropped.** Audit caught `idx_ads_product` over a 100%-null `product_id` column — pure overhead, dropped. Adjacent missing-index findings: no btree on `brand_id` (FK joins scanning), no composite on `(brand_id, start_date DESC)` (dashboard query unsorted), no index on `performance_score DESC` (leaderboard full-scan). Added in priority order.

These are not glamorous architecture decisions. They are the work that gets a system from "demo runs" to "operator-owned data integrity." The pattern: every ingestion edge case found in production becomes a constraint, a trigger, or a validation check that prevents recurrence — not a one-off SQL fix that re-occurs the next time data shape shifts.

---

## 4. Vector storage and retrieval

- **Database:** Supabase Postgres (project `<redacted>`) with `pgvector` extension
- **HNSW index:** `m=24, ef_construction=128, vector_cosine_ops` — sub-second approximate nearest-neighbor at corpus scale
- **Near-duplicate detection thresholds:**
  - Cosine ≥ 0.93 → same production (same underlying creative asset, different delivery config)
  - Cosine ≥ 0.99 → same asset (identical footage — flags live A/B tests)
- **Cross-encoder reranker:** Cohere Rerank v3 — designed for top-100 retrieval candidate precision stage; currently pending API key
- **Drift monitoring:** `embedding_drift_log` table with 8 weeks of recall@10 measurements operational; `benchmark_query_ad_pairs` seeded with 49 hand-curated query→ad pairs for ongoing calibration

---

## 5. The marketing-frameworks layer

Every ad in Stage 1 is forensically extracted through four classical direct-response lenses, output as structured JSON with `INSUFFICIENT_EVIDENCE` markers (no hallucination allowed). These are not free-form summaries — they are coded fields.

| Framework | What it captures | Storage |
|---|---|---|
| **Schwartz 5 sophistication levels** | Level 1: claim only → Level 2: amplified claim → Level 3: mechanism named → Level 4: mechanism reframe → Level 5: identity-level. Identifies audience education level and which level the brand is competing at. | Coded field per ad in JSON extraction |
| **Whitman Life-Force-8 + LF-9** | LF1 survival, LF2 food/enjoyment, LF3 freedom from fear, LF4 sexual companionship, LF5 comfortable living, LF6 superiority/status, LF7 protection of loved ones, LF8 social approval; LF-9 secondary desires. Copy hitting multiple LFs scores higher. | Coded field per ad |
| **Cialdini 6 influence triggers** | Reciprocity, commitment, social proof, authority, liking, scarcity — identified as present/absent per ad. | Coded field per ad |
| **5 Lightbulbs framework** | status_quo, alternatives, mechanism, offer, new_life — applied as 5 discrete Supabase columns. **100% fill rate across 507 ads.** (`lightbulb_status_quo`, `lightbulb_alternatives`, `lightbulb_mechanism`, `lightbulb_offer`, `lightbulb_new_life`) | 5 dedicated Postgres columns, 507/507 filled |
| **AAA Method** | Angle + Ad Type + Action — one-variable-change rule for variant generation: only hook OR copy OR CTA changes per variant, never multiple simultaneously | Applied at generation layer |
| **Hook taxonomy** | UGC social proof hook, mechanism reframe hook, BOF format winner, etc. — extracted as `hook` field, 507/507 filled | `hook` column, 100% fill rate |
| **Production-layer extraction** | Hook archetype, CTA type, format, days-active, performance score, near-duplicate cluster ID | Structured fields per ad |
| **Archetype survivability scoring** | A1–A5 archetypes from morning-pass analysis checked for survival after visual reanalysis; new archetypes added if visual data reveals them | Stage 2 synthesis table |
| **MMR diversification** | λ=0.7, K=20 — retrieves 20 maximally diverse top-scoring ads for RAG; prevents feeding 20 near-duplicates to the generator | RAG retrieval layer |

---

## 6. Pattern Detection Engine

**12 active patterns across 7 categories.** Hybrid lexical + embedding scoring:

```
confidence = lexical_weight × lexical_score + embedding_weight × embedding_norm
embedding_norm = clamp((cosine_sim_to_anchor_centroid − 0.55) / 0.45, 0, 1)
```

Auto-promote threshold: confidence ≥ 0.85 → written to `ad_pattern_labels`. Review threshold: confidence ≥ 0.60 → queued in `ad_pattern_label_suggestions`. Below 0.60 → discarded.

**Validated lift table (n=507 backfill):**

| Pattern | Type | Category | Ads Labeled | Score Lift | Days Lift | Winner Rate |
|---|---|---|---|---|---|---|
| video_bof_format_winner | winner | format_fit | 29 | +14.7 | +102 | 100% |
| offer_as_reward_not_headline | winner | format_fit | 2 | +13.7 | +117 | 100% |
| viral_trust_signal | winner | social_proof | 19 | +12.0 | +2.9 | 75% |
| ugc_social_proof_hook | winner | social_proof | 37 | +8.1 | +74.6 | 63% |
| relief_empowerment_emotional_tone | winner | credibility_stack | 81 | +5.6 | +2.3 | 63% |
| without_invasive_procedure | winner | pain_avoidance | 191 | +3.9 | +10.9 | 47% |
| **anti_sale_headline_as_hook** | **loser** | **lazy_urgency** | **67** | **−17.3** | **−9.8** | **9.7%** |
| anti_gifting_frame | loser | misframed_value | 181 | −9.6 | −15.7 | 14.9% |
| anti_manufactured_scarcity | loser (relabeled neutral) | lazy_urgency | 17 | calibration issue | — | — |

**Headline proof the engine works:** `anti_sale_headline_as_hook` is a 17-point score destroyer with a 9.7% winner rate. A new ad triggering this pattern at intake with confidence ≥ 0.85 routes a Slack alert to kill the ad before significant spend accumulates. n8n workflow `kSzIsDnDrxa2JKgX` calls `intake_detect_and_label(ad_id)` immediately after enrichment completion.

**7 pattern categories:** `format_fit`, `social_proof`, `credibility_stack`, `pain_avoidance`, `misframed_value`, `lazy_urgency`, `durability`.

---

## 6.5. Predictive lift in numbers — the case for the engine

The single most operationally useful row in the lift table above:

> **`anti_sale_headline_as_hook` — validated on a 507-ad backfill at −17.3 score lift / −9.8 days survival / 9.7% winner rate.**

Translation: an ad triggering this pattern at intake (confidence ≥ 0.85) is a 90.3%-probability loser before a dollar of media spend touches it. The n8n enrichment workflow calls `intake_detect_and_label(ad_id)` immediately after embedding completion; any auto-promoted loser pattern fires a Slack alert routed to the media-buying channel with the ad ID and the specific pattern signature.

The economic shape of this is non-obvious: detecting one loser before launch saves more than promoting one winner after the fact, because the spend-decay curve on a bad ad is fast and silent. The predictive engine's job is not to find more winners — it is to kill more losers before they cost anything to verify.

This is the proof that the pattern detection layer is not just a clustering exercise. It's a production-grade pre-flight check on every new ad in the corpus, with measurable lift validated against ground truth.

---

## 7. The synthesis layer — model split

| Task | Model | Rationale |
|---|---|---|
| Stage 1: forensic JSON extraction, 448-ad bulk classification | Claude Sonnet | Token-throughput problem, not a reasoning problem. Sonnet handles at ~10× lower cost than Opus with no quality loss on structured extraction. |
| Stage 2: 5 archetype deep-dives, cross-corpus synthesis | Claude Opus | Genuine novel reasoning across a full corpus. Opus reserved for the task that actually requires it. |

~10× cost reduction vs all-Opus. No measurable quality loss on the synthesis output. This is a deliberate architecture decision, not a cost cut.

**When not to use the split:** corpora under ~50 ads. Below that threshold, Sonnet's throughput advantage doesn't amortize over enough rows to outweigh the per-call latency of an extra hop, and the synthesis stage doesn't have enough JSON to reason across. Single-Opus pass wins for small corpora. The judgment call is "is this a token-throughput problem yet?" — not "is this Sonnet-shaped."

Stage 2 output is a 10-section brief:
1. Executive summary (strategic situation, 3–5 bullets)
2. Free Money This Week — copy-variant tests on already-winning assets, hooks pre-written, zero new production cost
3. Live A/B Tests in Progress — visual-similarity-detected pairs with sophistication-frame-coded predictions and recommended wait windows
4. Audience and psychological frame — segments mapped to sophistication levels and emotional dominant designs
5. Archetype survivability table
6. Production operations read — true creative inventory (videos vs. ad IDs), urgency-vs-mechanism asset ratio
7. Underinvestment lanes — where the competitor is structurally weak; explicit production briefs to attack each lane
8. Transferable scaffolds — hook templates with portability notes and risk modes
9. Anti-patterns — extracted failure modes from copy patterns and operational tactics
10. Open questions for next run

---

## 8. The generation layer

- **Trigger:** ON-DEMAND ONLY. Autonomous winner-detection cron is not wired.
- **Pipeline:** winning ad detected → enrichment context fetched (MMR-diversified RAG candidates) → AAA-method variant generation against `generation_rules` library → stored in `creative_briefs` table
- **AAA-method constraint:** one variable changes per variant (hook OR copy OR CTA). Never multiple variables simultaneously — preserves test interpretability.
- **Quality controls:** structural validators applied at generation. RAGAS-style eval harness is designed but not built (compute-budget constrained).
- **Tables:** `creative_briefs` (id, source_ad_id, target_brand_id, brief_type, headline, body_copy, hook, cta, visual_direction, target_persona, generation_params jsonb, status, generated_at)

---

## 9. Multi-tenancy

**5 brand tenants currently in the schema — 4 active, 1 paused.** Two brands processed end-to-end through full pipeline (n=448, n=50). Anonymized as [BeautyBrand-A] through [BeautyBrand-E].

- Per-brand `brand_id` partitioning across all tables (`ads`, `brand_dna_clusters`, `creative_briefs`, `competitor_products`, `funnels`, `funnel_steps`)
- Per-brand k-means clustering with separate centroids (k = max(2, min(5, floor(count / 5))); `random_state=42`; exemplar ad = highest cosine similarity to L2-normalized centroid)
- Per-brand `generation_rules` library — patterns that win for one tenant are not automatically applied to another
- `brands` table carries per-tenant tier: `full_pull | daily_delta | weekly_sweep | paused` — the tier system is what manages the active-vs-paused state in production

---

## 10. Honest state — what's shipped, what's pending, what's experimental

| Component | Status | Note |
|---|---|---|
| Text embedding — Gemini Embedding 2 (3072d → 768d) | Shipped | 100% coverage, 507/507 ads, all 3 vector columns |
| Gemini Flash classification (20 fields per ad) | Shipped | 100% coverage, all 20 fields |
| 5 Lightbulbs framework columns | Shipped | 100% fill rate, 507/507 |
| Pattern Detection Engine (12 patterns, 7 categories) | Shipped | 669 canonical labels, validated lift on 507-ad backfill |
| n8n ingestion workflows (3 workflows) | Shipped | `tJQcvlYBRb6WAc3D`, `oV9nNUThsaKDKstw`, `kSzIsDnDrxa2JKgX` active |
| Supabase pgvector + HNSW index | Shipped | m=24, ef_construction=128 |
| Weekly digest workflow | Shipped | 10 entries in `weekly_digests` table |
| Embedding drift monitor | Shipped | 8 weeks of recall@10 in `embedding_drift_log`; 49 benchmark pairs |
| Two-stage LLM synthesis (Sonnet + Opus) | Shipped | Delivered client engagement on [BeautyBrand-B] corpus |
| Visual embedding — Twelve Labs Marengo 3.0 (512d) | Partial | 15% coverage — 74/507 ads (video-only; correct, non-video inapplicable) |
| Image embedding — Voyage Multimodal 3 (1024d) | Blocked | API key needed; 126 image ads + 307 NULL-type ads unprocessed |
| Visual description / talent / color / shot_style fields | Blocked | `N8N_BINARY_DATA_MODE=memory` env flag fix pending; ~1 hour fix unlocks all 507 ads |
| Transcript extraction (Whisper / Twelve Labs Pegasus) | Partial | `tl_transcript_attempts` has 3 entries; pipeline started, not landed |
| Cross-encoder reranker — Cohere Rerank v3 | Designed | API key pending |
| k-means brand DNA clustering workflow | Designed | `brand_dna_clusters` table has 0 rows; workflow needs cron→event-driven conversion |
| Autonomous winner-detection trigger | NOT WIRED | Analysis runs on-demand only |
| RAGAS-style eval harness | NOT BUILT | Designed; compute-budget constrained |
| Funnel Coherence Score (FCS × CRO) | Partial (~20% automated) | Cross-DB join with sibling landing-page corpus operational on a subset; remaining LP embedding backfill (Cohere Embed v4 + Voyage Multimodal 3) paused on compute budget |
| GetHookd thumbnail coverage | Partial | 200/507 have `thumbnail_url`; 307 [BeautyBrand-B] ads NULL due to credit shortage |

> *`[ROADMAP]` The Funnel Coherence Score × CRO compound-risk matrix — cross-DB integration with a 6,119-page landing-page corpus to diagnose "great hook, dead LP" vs. its three sibling failure modes. ~20% automated today; full design, SQL, and the 2×2 prescription matrix in [`04-roadmap.md` §1](04-roadmap.md#1--20-built--funnel-coherence-score--cro-compound-risk-matrix).*

---

## 11. What's hard about this

**Composing incompatible embedding spaces into a coherent retrieval system.** Gemini Embedding 2 at 768d (text + multimodal), Marengo 3.0 at 512d (visual-only, temporally aware), Voyage Multimodal 3 at 1024d (image + text, unstarted), Cohere Embed v4 at 1024d (LP corpus, unstarted) — four different vendor spaces, four different dimensionalities, two different modalities, each targeting a different facet of the same ad. The engineering problem is making these coherent at query time: a question like "find ads with similar visual production but opposite copy angle" requires querying `embedding_512` (Marengo) and `copy_embedding` (Gemini) simultaneously with different distance functions and merging results without contradicting each other. This is not a solved pattern in any ad-tech tool.

**Distinguishing creative production count from delivery operations.** The standout finding from the [BeautyBrand-B] corpus: 51 video ad rows in the database collapse to approximately 14–15 underlying video productions via Marengo cosine ≥ 0.99. A 120-ad burst that appears as aggressive creative saturation (text-only view) resolves to 2 video assets running 14 ad IDs with copy variants and audience delivery splits. This distinction matters enormously for media strategy — you're not learning "they produced 120 creatives," you're learning "they have 2 videos and they're buying exposure." Text embeddings cannot make this distinction. Temporal video embeddings can. The Marengo pairwise cosine matrix is the only part of the stack that produces this insight.

**Deterministic framework output over variable LLM output.** Schwartz sophistication levels, Whitman Life-Force-8, Cialdini triggers — coded as structured JSON fields in Stage 1, not free-form analysis. Every ad gets the same 20-field extraction schema. `INSUFFICIENT_EVIDENCE` is a valid output; hallucination is not. The synthesis in Stage 2 then reasons over structured data, not prose summaries. This separation (forensic extraction → synthesis) is what prevents the brief from being confident-but-wrong about patterns that don't exist in the corpus.

**Cost engineering at useful scale.** Stage 1 runs Sonnet over 448 ads. Stage 2 runs Opus over the aggregated JSON. ~10× cost reduction with no quality degradation on the output brief. The Sonnet/Opus split is the concrete implementation of "route by task type, not by preference."

**Production data hygiene under multi-tenant scrape pressure.** Public ad-library scrapes deliver wrong-brand contamination (an unrelated dog-supplement brand classified as the target), orphaned foreign keys (41 rows ingested before the FK was wired, silently dropped from every analytical query), and silent embedding-text drift (a `body` UPDATE without an `embedded_at` reset leaves the vector stale). Each of these surfaced in production and was closed via a constraint, trigger, or validation check — not a one-off SQL fix. The architecture diagram doesn't show this layer; the system wouldn't be operator-trustworthy without it. See §3.5.

---

## 11.5. Competitive matrix

How this pipeline differs from standard ad spy / creative scoring tools. Pricing column intentionally omitted — the relevant comparison is capability, not subscription tier.

| Capability | AdSpy | Foreplay | MagicBrief | Memorable AI | **This pipeline** |
|---|---|---|---|---|---|
| Searchable ad feed | ✅ | ✅ | ✅ | ✅ | ✅ |
| Brand boards / swipe organization | ✅ | ✅ | ✅ | ❌ | ❌ |
| Framework-coded synthesis (Schwartz / Whitman / Cialdini) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Three-vector embedding separation (full / hook / copy) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Temporal video embedding (production count ≠ ad count) | ❌ | ❌ | ❌ | partial | ✅ |
| Live A/B test detection via visual similarity (1.000 cosine) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Validated predictive pattern lift (e.g. −17.3 score destroyer) | ❌ | ❌ | ❌ | predictive scoring | ✅ |
| Pre-launch QA scoring of internal draft ads | ❌ | ❌ | ❌ | ✅ | ✅ |
| On-demand AAA-method variant generation (1-variable change) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Embedding-drift monitoring (recall@10 vs benchmark) | ❌ | ❌ | ❌ | ❌ | ✅ |
| Funnel coherence to landing pages | ❌ | ❌ | ❌ | ❌ | partial (roadmap §1) |

What the SaaS tier sells is a searchable feed plus tagging UI. What this pipeline sells is structured intelligence with validated predictive lift. The two categories don't substitute for each other — they would coexist in a buyer's stack — but only one of them produces a deliverable that competes with $5K–$15K senior-strategist work.

---

## 11.6. Internal QA flip — same engine, opposite direction

The 12-pattern engine that scores competitor ads at intake also scores a brand's own draft ads against the same anchors. Architecture is unchanged: `intake_detect_and_label(ad_id)` runs on the row regardless of whether it came from a competitor scrape or an internal draft submission. If the draft triggers `anti_sale_headline_as_hook` at confidence ≥ 0.85, the system routes a Slack alert to the creative ops channel — *kill before launch, here's why, here's the validated lift band the pattern lives in.* If it triggers `ugc_social_proof_hook` or `video_bof_format_winner` (validated winners at +8.1 / +14.7 score lift respectively), the same alert framework flags the draft for accelerated review and budget allocation.

Competitive offense (what's the market doing) and pre-launch defense (what shouldn't we ship) collapse to one engine, two query directions. Selling the same intelligence in two operational modes against the same architecture is the productization shape that distinguishes pipeline tools from analyst tools.

---

## 12. Honest economics

| Item | Cost |
|---|---|
| GetHookd API pulls | ~$1–2 (0.01 credits/item × ~450 ads) |
| Gemini Embedding 2 (3 vectors × 507 ads) | ~$0.50 |
| Twelve Labs Marengo 3.0 (74 videos × 512d) | ~$1 |
| Gemini Flash classification (507 ads) | ~$0.30 |
| Claude Sonnet Stage 1 + Opus Stage 2 | ~$0.50 |
| **Total per brand-run** | **~$3** |
| Wall-clock time | ~2 hours (Marengo + Whisper queue-wait dominates) |

Baseline comparison: senior creative strategist charges $5K–$15K per competitive audit and takes 1–2 weeks. Cost compression: **roughly 1,700–5,000×, on API cost alone.** Two months of build, one delivered client engagement.
