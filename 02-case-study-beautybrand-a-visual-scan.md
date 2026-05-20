---
type: portfolio-case-study
created: 2026-05-15
source: Creative Intelligence Pipeline (delivered client engagement)
tags: [portfolio, fde-evidence, case-study, creative-intelligence]
---

> **Note:** Sanitized case-study export from a production client engagement. All competitive-intelligence data sourced from the public Meta Ad Library. Brand names anonymized ([BeautyBrand-A] = the client's primary brand competitor, [BeautyBrand-B] = a secondary brand). All verbatim ad copy preserved as-is — it's already public Meta Ad Library content.

# [BeautyBrand-A] — Brand-Wide Creative Scan v2 (Visual Enriched)

> **Scope:** n=448 ads (9 PetLab Co. dog ads dropped from raw 457). Competitor-frame intelligence only — all pain point, persona, and mechanism fields sourced from [BeautyBrand-A]'s own ad copy, not verified customer voice. VOC sections marked INSUFFICIENT EVIDENCE per prompt rules. Visual embedding data (Marengo 3.0, 512-dim) applied to 51 of 448 video ads. Images (99 ads) and unset media_type (298 ads) are text-only; visual sections tag these as INSUFFICIENT EVIDENCE — visual data unavailable for static images and unclassified media.

> **Acronyms used throughout:** **TOF / MOF / BOF** = Top / Middle / Bottom of Funnel — cold acquisition vs. warm consideration vs. retargeting/closing. A brand running "76% BOF with no TOF refill pipeline" is harvesting retargeted audiences but not acquiring new cold traffic — when the retargetable pool saturates, the conversion funnel collapses.

---

## Data Quality

```json
{
  "data_quality": {
    "n_inputs": 448,
    "source_mix": [
      "GetHookd Meta ad scrape — marketer copy only",
      "Marengo 3.0 visual embeddings on 51/448 video ads"
    ],
    "confidence": "medium",
    "caveats": [
      "Competitor-frame only: all pain_point, persona, mechanism, and lightbulb fields are the brand's claimed signals, not verified customer voice.",
      "VOC sections (objections from customer voice, dream outcomes from reviews, identity_statements) = INSUFFICIENT EVIDENCE — no reviews, comments, or support transcripts available.",
      "Visual embedding coverage: 51/448 ads are video (has_visual=true). 406 ads have no embedding. All cluster analysis applies only to the 51-ad video subset.",
      "Image subset (99 ads): INSUFFICIENT EVIDENCE — visual data unavailable for static images. Text-only signals apply.",
      "Unset media_type (298 ads): treated as text-only; no visual classification possible.",
      "performance_score available for 292/448 ads. Null scores typically indicate a GetHookd data-capture gap or a date range outside the panel window — not zero conversions. A 47-day active run with null score is the strongest success signal in the corpus: direct-response brands kill losers fast and no operator sustains 47 days of spend on a true zero.",
      "CTA type: 439/448 ads use SHOP_NOW. 9 use LEARN_MORE (all editorial/expert-comparison format).",
      "Mother's Day BOGO burst (Apr 24-28): ~120+ near-identical ads in 5 days dominate recency window. Recency-weighted analysis would overweight this event; all counts below are raw frequency across the full corpus."
    ]
  }
}
```

---

## DIFF VS MORNING — What Visual Data Makes Newly Visible

Morning's text-only scan treated 448 ads as distinct creative units compressed into ~35 conceptual clusters based on copy. Visual embedding data on the 51 video ads reveals a more extreme consolidation: the actual underlying creative asset count for the video portion is approximately **14-15 distinct productions** running as 51 ad rows.

### New finding 1: The two mega-clusters expose the Mother's Day BOGO as a 2-asset campaign, not a 14-asset campaign

| Cluster | Ad IDs | Sim | Hook in corpus | Morning read |
|---|---|---|---|---|
| Mega-A | 94632731, 94790207, 94632824, 95020208, 94790208, 94790209, 95021639 | 1.000 | "Mom deserves more than another candle." (4x) and "Our Biggest Sale Ever: Buy 1, Get 1 FREE" (3x) | Multiple separate BOGO ads |
| Mega-B | 94632737, 94790217, 95020213, 94790214, 94790215, 94632823, 95021634 | 1.000 | "Mom deserves more than another candle." (7x) | Multiple separate BOGO ads |

At 1.000 cosine similarity, Mega-A and Mega-B are each **one underlying video asset** running under 7 ad IDs with different copy overlays (hook text differs between ads in the cluster). The entire ~120-ad Mother's Day BOGO burst, which morning flagged as "the most aggressive single-event saturation in this competitive set," is built on **2 underlying video productions**. This is not creative volume — it is copy and audience split testing at industrial scale on two finished videos.

Implication for a media buyer: the "120-ad burst" becomes a different signal. [BeautyBrand-A] is not running 120 creative decisions; they are running 120 delivery permutations on 2 assets. The creative bet is small (2 videos) and the allocation bet is huge (the entire Mother's Day budget distributed across copy and audience variations on those 2 assets). This is a CRO/retargeting operations move, not a creative program.

Cluster F (95020199, 95020201, 95020246, sim 0.989–0.993) also resolves to 1 additional "Mom deserves" video asset with 3 ad IDs. So the Mother's Day video creative is at minimum 3 distinct assets running as 18+ ad IDs, plus 80+ image/unclassified formats on top.

### New finding 2: Cluster C resolves "This is how busy moms do foundation" to a single production

Cluster C (94107397, 94107677, 94107726, 94107764, sim 0.985–0.991) contains 4 ads with identical hooks ("This is how busy moms do foundation") running as PRODUCT_DEMO. All 4 score 91 in performance. Morning's scan grouped these correctly by copy; visual data confirms they are **one video production** copy-tested across 4 ad IDs. The 91 performance score across all 4 is consistent with a single creative being tested — the scores don't diverge because there's no creative variance to diverge on.

This is the most strategically interesting cluster in the video library. "This is how busy moms do foundation" is the only video creative in the corpus that (a) targets a persona trigger (busy moms) rather than a product mechanism, (b) has 4 copy splits at identical performance scores suggesting the hook is the stable signal and the brand hasn't yet found a copy variable that moves results, and (c) has visual uniqueness that makes it stand apart from the BOF urgency clusters.

### New finding 3: Clusters D and E are the "Every spring" video — a single production running as 8 ad IDs

Cluster D (95020202, 95020218, 95020224, sim 1.000) and Cluster E (95020212, 95020221, 95020244 + 94425722, 94425759, sim 1.000 within E, 0.933 between D/E) share the same hook: *"Every spring you buy a new foundation. Every spring it's the wrong shade. Not this time."* The D/E visual separation (0.933 between clusters) suggests **2 underlying videos** within Cluster E — the main 3-ad group at 1.000 plus the 94425722/94425759 pair at 1.000 to each other and 0.933 to the rest of E. Combined with Cluster D: 8 ad IDs, **3 video assets**, 1 hook concept.

Morning's scan identified the "Every spring" hook family (which includes the shorter "Every spring you buy a new foundation.") as a 27-ad cluster totaling ~50 saturation variants at the text level. Visual data reveals the video subset of this hook is 2 productions running as 8 video IDs. The other 42+ instances in the corpus are images or unclassified media.

### New finding 4: Pair H is the mechanism story in dual delivery

Pair H (95020211 ↔ 95020230, sim 1.000) contains two visually identical video ads with **different hooks**: "The viral skin-tone adapting Foundation" vs. "After decades of settling for 'close enough' shades, there's finally a better way." This is the purest copy-split test signal in the corpus: one video asset, two hook framings, head-to-head. Morning correctly identified these as Archetype 6 (scarcity body) vs. Archetype 2 (mechanism reframe) respectively in the text scan. Visual data reveals they are the **same video** — meaning [BeautyBrand-A] is directly testing whether the mechanism reframe hook or the "viral" social proof hook converts better on identical footage.

This is the most actionable competitive intelligence finding: whichever hook is scaling off this asset tells you whether their core audience converts on mechanism sophistication (A2) or social validation ("viral") framing at that funnel stage.

### New finding 5: True visual outliers identify the only non-BOF creative investments

After accounting for all clusters, the visual outlier ads — those furthest from all cluster cores — are:

- **94425813** (score=81): *"10,000+ Women Over 50 Are Obsessed With This Foundation"* — UGC_TESTIMONIAL. Only mature-skin social proof UGC video in the library. Visually isolated from all BOF clusters.
- **94425818** (score=61): *"847 Orders in Last Hour - Almost gone"* — urgency/social proof hybrid. Lower performance than the mechanism clusters.
- **Pair I** (93373500, 93585264, sim 0.893, both score=91): *"The Lip Stain You've Been Looking For! 👄"* — PRODUCT_DEMO. Two near-duplicate Lip Stain demos, both at 91 score, visually distinct from all Foundation clusters. This is a separate creative system for the Lip Stain SKU.

The visual outliers are not random. They map to the only two product lines that are NOT the color-changing Foundation: the Lip Stain (Pair I) and the mature-skin UGC for the Foundation. The entire Foundation urgency machine (mega-clusters A/B, D/E, F) is visually contained within the BOF promo system. The mechanism story (Pair H) sits at the edge. The non-promo creative sits in visual isolation.

### Archetype survival check — do morning's A1-A5 survive visual reanalysis?

| Morning archetype | Visual status | Finding |
|---|---|---|
| A1 — Compliments-Led UGC (Lip Stain) | CONFIRMED | Pair I (sim 0.893) resolves the Lip Stain video cluster. Visually separate from Foundation clusters. The UGC testimonial format is a distinct creative system. |
| A2 — Mechanism-Reframe Foundation ("Decades of settling") | REFINED | Pair H reveals this hook runs on a shared video asset with the "viral" hook. Not a standalone creative investment — a copy-split test. Visual data adds urgency to track which hook wins. |
| A3 — Microblading Reframe (Brow Serum) | INSUFFICIENT EVIDENCE — no Brow Serum video ads appear in the visual cluster data. The Brow Serum ads are not in the video subset with embeddings. Text-only signal persists from morning. |
| A4 — Mature Skin Persona ("Foundation Was Over For Me At 52") | PARTIALLY CONFIRMED | Outlier 94425813 ("10,000+ Women Over 50") is the only mature-skin video with a score (81) and it's a visual outlier — separate production from the urgency machine. The "Foundation Was Over at 52" archetype itself is not confirmed in the video embedding set, suggesting it may be image or unclassified format. |
| A5 — Expert Comparison Frame ("Beauty Expert Tests") | INSUFFICIENT EVIDENCE — no expert-comparison video appears in the visual clusters. This archetype may be running as image/static creative. The 9 LEARN_MORE CTA ads in the corpus likely include these; media_type for those is not confirmed video. |

**Net verdict:** A1 survives intact. A2 is refined (now understood as copy-split test on one video). A3 and A5 are unverifiable in the visual dimension (may be image-only formats). A4 is partially confirmed via the outlier UGC but the core "at 52" hook is unconfirmed in the video subset. The visual clusters do not reorganize the archetypes — they sharpen them by revealing production realities.

**The "settled mechanism" thesis from morning:** Morning argued [BeautyBrand-A] has a settled mechanism story and is squeezing it via volume. Visual data **strongly supports this**: 14-15 underlying video concepts producing 51 ad rows, with the BOF urgency machine (mega-clusters A, B, D, E, F) representing 5 underlying assets running as 25+ video IDs. The mechanism story (A2) and persona story (A4) are at the periphery. [BeautyBrand-A] is not investing in new mechanism concepts at the video level — they are investing in copy and delivery variation on settled productions.

---

## Audience Segments (Competitor-Frame Proxy)

INSUFFICIENT EVIDENCE for VOC-grounded identity statements. The following uses [BeautyBrand-A]'s `target_persona` field as a proxy, with explicit caveat that these reflect the brand's assumption about their buyer, not confirmed customer voice.

| Segment | Est. share | Trigger (marketer's frame) | False solution named | Signal type |
|---|---|---|---|---|
| Shade-frustrated Foundation buyer | ~35% | Bought multiple Foundations that oxidized, didn't match, or caked | Every other Foundation on the market | buyer |
| Mature skin / women 50+ | ~15% | Fine lines, cakey texture, "Foundation isn't for me anymore" | Surgery, Botox, expensive creams | buyer |
| Lip enhancement seeker (no needles) | ~12% | Wants fuller lips without injections or filler | Lip fillers, injections | buyer |
| Busy mom / time-poor | ~8% | No time for shade-matching; needs fast, no-step solution | Complex multi-step routines | buyer |
| Brow-thinning (post-overpluck or aging) | ~8% | Sparse brows after overplucking or hormonal change | Microblading, tattooed brows, pencil filling | buyer |
| Gift buyer (Mother's Day, holiday) | ~22% | Seasonal: "something better than a candle for mom" | Candles, generic gift sets | buyer |

Note: the 22% gift buyer estimate is driven by the Mother's Day BOGO burst (90+ "Mom deserves more than another candle" ads + 57+ "Our Biggest Sale Ever" ads, all at 4-5 days active). This is a recency artifact — the corpus was pulled while the Mother's Day campaign was live. True evergreen segment distribution likely weights shade-frustrated buyer at ~45-50% and gift buyer much lower.

---

## Pain Points (Competitor-Frame Only)

| Rank | Pain | Frequency | Exact phrasing (marketer's copy, verbatim) | Emotional charge | Signal type |
|---|---|---|---|---|---|
| 1 | Shade mismatch / oxidizing Foundation | established (16x as hook alone, ~50+ total variants) | "Every spring you buy a new foundation. Every spring it's the wrong shade." | med | buyer |
| 2 | Unsatisfied shade quest cost | established (15x POV hook, ~25+ total) | "POV: You stop buying 6 foundations a year trying to find your shade." | med-high | buyer |
| 3 | Social validation of lips lacking | established (15x) | "I've been getting sooo many compliments on my lips after using [beautybrand-a]" | high | user |
| 4 | Foundation failure on mature skin | established (8x across A4 variants) | "every foundation I tried would settle into my fine lines, turn orange by noon, and make me look older instead of younger" | high | buyer |
| 5 | Resignation to "no foundation for me" | established (6x UGC/demo variants) | "I'd accepted that foundation just wasn't for mature skin anymore." | high | buyer |
| 6 | Brow thinning (aging/overpluck) | established (8x hook) | "Sparse, overplucked brows? Not anymore." | med | buyer |
| 7 | Microblading cost/pain barrier | emerging (7x Brow Serum cluster) | "I thought I had to get microblading..." | med-high | buyer |
| 8 | Morning routine time pressure | emerging (4-5x busy-moms cluster) | "School bags. Coffee. No time." | med | buyer |
| 9 | Injections/filler as the only lip option | emerging (4x across compliments cluster body copy) | "Unlock celebrity-worthy lips without the injections" | med | buyer |
| 10 | Foundation decaying by midday | weak (3x in A4 body) | "turn orange by noon" | high | user |

Frequency bands: weak = 1-2 distinct ads, emerging = 3-7, established = 8+.

---

## Dream Outcomes (Competitor-Frame Proxy)

INSUFFICIENT EVIDENCE for VOC-grounded dream outcomes. Proxy from [BeautyBrand-A]'s `lightbulb_new_life` and ad body copy:

- "celebrity-worthy lips without the injections" — outcome = celebrity-grade appearance achieved without medical gatekeeping
- "Within minutes, I looked 10 years younger—and it lasted all day" — outcome = age reversal, time-compressed, durable
- "I've been getting sooo many compliments on my lips" — outcome = social feedback event (compliments), not product feature
- "No shade quiz. No returns. It just works." — outcome = elimination of friction and decision cost
- "fresh, natural skin before you run out the door" — outcome = social readiness without effort
- "fuller, healthier-looking brows—without needles, makeup, or expensive treatments" — outcome = natural appearance, no intervention required

Pattern: [BeautyBrand-A] consistently frames outcome as **social-readiness and frictionless beauty**, not clinical improvement. The [BeautyBrand-B] comparison is instructive — [BeautyBrand-B] frames outcome as mechanism vindication ("the collagen finally penetrates"), [BeautyBrand-A] frames outcome as social event ("compliments," "looked 10 years younger"). [BeautyBrand-A]'s dream outcomes are about how others perceive you, not what the product does to your biology.

---

## Objections (Competitor-Frame Only)

INSUFFICIENT EVIDENCE — no customer comment data. Competitor-frame proxy: objections the brand pre-empts in copy.

| Objection | Frequency | Brand rebuttal in copy (verbatim where available) | Proof type used |
|---|---|---|---|
| "Foundation won't match my skin tone" | established | "color-changing formula adapts to YOUR unique skin tone — no more guessing, no more mismatches" | Mechanism specificity (60-second adaptation claim) |
| "I'll have to deal with the wrong shade again" | established | "No shade quiz. No returns. It just works." | Triplet elimination of friction |
| "Injections are the only way to get real lip volume" | emerging | "Unlock celebrity-worthy lips without the injections" | False-solution negation |
| "Foundation isn't for mature skin" | emerging | "color-adapting technology that actually works WITH aging skin instead of against it" | Mechanism + persona acknowledgment |
| "Microblading is my only option for brows" | emerging | "without needles, makeup, or expensive treatments" | Triplet negation of alternatives |
| "Cosmetic treatments like this require expensive professional help" | emerging | "In Korea — the world's most advanced beauty market — women rely on smart formulas, not needles." | Geographic authority (Korea beauty frame) |
| "This deal won't last / I've seen fake urgency before" | established (BOF) | "FINAL 287 BOTTLES - Color Changing Foundation is almost sold out" / "847 Orders in Last Hour - Almost gone" | Specificity as urgency proof (Hopkins move: specific numbers feel real) |

---

## Mechanism Beliefs (Marketer's Claimed Mechanisms)

| Belief | True/False/Unknown | How brand exploits or corrects |
|---|---|---|
| "Shade-matching is guesswork; you always buy the wrong one" | True (per brand's market framing) | Reinforces as the core status quo to disrupt; uses it as the problem foundation |
| "Color-adapting formula reads and matches your skin tone in 60 seconds" | Unknown — mechanism claimed, no independent verification in corpus | Specificity ("60 seconds") functions as Hopkins proof; claimed without citation |
| "Korean beauty = more advanced than Western beauty" | Unknown — cultural authority shortcut | Used in the Botox-comparison ad; "Korea" serves as an authority token |
| "Natural/dermatologist-approved Brow Serum regrows hair" | Unknown — regulatory claim, not verified | "dermatologist-approved" as authority token; "regrow" implies clinical result |
| "Lip plumpers give real results without injections" | Unknown | False-solution negation ("without injections") used as the differentiating claim |
| "Foundation cakey texture / oxidizing = universal fail" | True as shared complaint (per 16+ foundation mechanism ads) | Treated as given truth; brand exploits rather than corrects |

---

## High-Value Phrases (Verbatim from Corpus, with Frequency Counts)

These are phrases that appear verbatim in the corpus and have been used as hooks or body copy across multiple ads. Frequency = number of ads where this exact string appears as the hook.

| Phrase | Frequency | Use for | Notes |
|---|---|---|---|
| "Mom deserves more than another candle." | 90x | hook | Mother's Day BOGO anchor hook. Highest single-phrase frequency in corpus. |
| "Our Biggest Sale Ever: Buy 1, Get 1 FREE" | 57x | hook | BOGO secondary hook. |
| "Treat Mom (& You) — Buy 1, Get 1 FREE" | 34x | hook | BOGO tertiary hook. |
| "Every spring you buy a new foundation." | 27x | hook | Mechanism reframe hook — season as the trigger of pain recurrence. |
| "You've been thinking about it." | 27x | hook | Retargeting / consideration close hook. Incomplete sentence drives curiosity. |
| "FINAL 287 BOTTLES - Color Changing Foundation is almost sold out" | 19x | hook | Specificity-as-urgency hook (287 bottles, not "almost sold out"). |
| "847 Orders in Last Hour - Almost gone" | 17x | hook | Social proof + urgency hybrid. Specific number per Hopkins. |
| "Never buy the wrong shade again" | 16x | hook | Outcome-framed mechanism hook. |
| "POV: You stop buying 6 foundations a year trying to find your shade." | 15x | hook | Identity frame — prospect imagines the outcome state, not the product. |
| "I've been getting sooo many compliments on my lips after using [beautybrand-a]" | 15x | hook | Externalized social proof as the outcome. Longest-running lip hook. |
| "The viral skin-tone adapting foundation" | 12x | hook | Social proof ("viral") + mechanism ("adapts") in 6 words. |
| "Last spring we ran this sale for 5 days. It sold out in 2." | 11x | hook | Scarcity with historical precedent — more credible than generic countdown. |
| "Every spring you buy a new foundation. Every spring it's the wrong shade. Not this time." | 10x | hook | Extended tricolon version — parallel structure, surprise reversal on third beat. |
| "Unlock celebrity-worthy lips without the injections" | body | body | False-solution negation with aspirational outcome. High-leverage body opener. |
| "No shade quiz. No returns. It just works." | body | body | Triplet friction-elimination. Works as standalone CTA bridge. |
| "color-changing formula adapts to YOUR unique skin tone" | body | body | Mechanism claim — capital YOUR is deliberate emphasis signal. |
| "No settling. No oxidizing. No cakey texture." | body | body | Triplet negation of specific failure modes. Use only if prospect knows the terms. |
| "School bags. Coffee. No time." | hook/body | hook | Persona recognition in 4 words. Fragment structure mirrors the rushed state. |
| "After decades of settling for 'close enough' shades, there's finally a better way." | 7x | hook | Mechanism reframe — best non-promo hook in corpus. |
| "Sparse, overplucked brows? Not anymore." | 8x | hook | Problem-aware hook, direct address. Two sentences, total work done. |
| "I thought I had to get microblading..." | 7x | hook | False-solution reframe, trailing ellipsis as open loop. |
| "I Thought Foundation Was Over For Me At 52" | 6x | hook | Age-specific resignation narrative. |
| "This is how busy moms do foundation" | 4x | hook | Persona identity hook. "How" implies an insider method. |
| "Why Women 50+ Are Choosing This Over Botox" | 4x | hook | Competitor-replacement frame with age qualifier. |

---

## Creative Angles (Visual Cluster Data Integrated Where Available)

### A1 — Compliments-Led UGC (Lip Stain anchor)

- **Awareness stage:** solution-aware
- **Sophistication:** 3
- **Primary emotion:** Social validation, surprise
- **Biases activated:** Social proof (double-stacked: the hook is a social event; the body contains a named testimonial), loss aversion ("without the injections" = you don't need to pay for the alternative)
- **Format recommendation:** UGC_TESTIMONIAL
- **Visual cluster:** Pair I (93373500 ↔ 93585264, sim 0.893) — two near-duplicate Lip Stain PRODUCT_DEMO videos, both at performance_score 91. Both visually isolated from the Foundation clusters. The Lip Stain creative system is a separate production with different visual grammar from the urgency machine.
- **Hook (verbatim):** "I've been getting sooo many compliments on my lips after using [beautybrand-a]"
- **Body opener (verbatim):** "Unlock celebrity-worthy lips without the injections..👇🏽"
- **Evidence base:** 15 ads using this exact hook; the cluster runs from 140 days (the control) to recent saturation variants. Lip Stain's longest-running evergreen.
- **Visual note (new):** Pair I confirms the Lip Stain creative is a separate visual system — 2 underlying videos running at 91 performance, neither absorbed into the Foundation urgency cluster. Morning's text scan grouped the lip creative by copy; visual data confirms the creative production system is separate.
- **Test priority:** A
- **1-var test:** Specificity of the compliment source. "Getting sooo many compliments" is diffuse. Test: "My sister asked if I got fillers — and got mad when I said no." This pulls the false-solution ("injections/fillers") into the social proof statement, doing double work in one hook.

---

### A2 — Mechanism-Reframe Foundation ("Decades of settling")

- **Awareness stage:** solution-aware to product-aware (works at both stages simultaneously)
- **Sophistication:** 4
- **Primary emotion:** Curiosity + vindication (the problem was the category, not them)
- **Biases activated:** Reframe (category status quo = normalized failure), curiosity gap, authority (implicit: "finally a better way" implies someone fixed what others didn't)
- **Format recommendation:** PRODUCT_DEMO
- **Visual cluster:** Pair H (95020211 ↔ 95020230, sim 1.000) reveals A2 runs on the same underlying video as the "viral" hook. Morning analyzed these as separate creative strategies; they are a copy-split test on a single asset. **This is the most actionable visual finding for A2: track which hook version (mechanism reframe vs. "viral" social proof) is scaling.**
- **Hook (verbatim):** "After decades of settling for 'close enough' shades, there's finally a better way."
- **Body anatomy (verbatim):** "This innovative foundation actually adapts to YOUR unique skin tone -no more guessing, no more mismatches. ✨ Matches fair to medium tones flawlessly ✨ 100% cruelty-free & vegan formula ✨ Covers age spots & blemishes naturally. See how it works: [URL redacted]"
- **Evidence base:** 7x as exact hook; ~15 total mechanism-reframe variants at 111 days (control) through recent tests. Only sustained sophistication-4 non-promo hook in the corpus.
- **Visual note (new):** Pair H's 1.000 similarity collapses A2 and the "viral" hook into a single video. This means the two hooks are being directly head-to-head tested. Neither is a separate creative investment. Whichever survives longer in active run (check delivery data) is the winner.
- **Test priority:** A
- **1-var test:** Specificity of the sunk cost. "Decades of settling" is abstract. Test: "You've thrown away 47 foundations because they didn't match. Stop guessing." — Hopkins specificity on the cost of the status quo.

---

### A3 — Microblading Reframe (Brow Serum)

- **Awareness stage:** problem-aware → solution-aware
- **Sophistication:** 4
- **Primary emotion:** Relief + curiosity (the scary/expensive option turns out to be unnecessary)
- **Biases activated:** False-solution reframe, sunk cost reversal, triplet negation of alternatives
- **Format recommendation:** UGC_TESTIMONIAL
- **Visual cluster:** INSUFFICIENT EVIDENCE — no Brow Serum video ads appear in the visual embedding set. A3's video ads (if any) were not captured in the 51-ad video subset or are running as image format. Text signal from morning's scan stands.
- **Hook (verbatim):** "I thought I had to get microblading..."
- **Body opener (verbatim):** "If your brows have thinned or were always thin, you're not alone. Most women just accept it—or rely on makeup to fake what used to come naturally."
- **Evidence base:** 7x as exact hook, 71 days at TOF. Anomaly in a 76% BOF brand — the only genuinely TOF creative running at meaningful duration.
- **Visual note (new):** Visual data unavailable for this archetype. Cannot confirm whether it's a single production or multiple shoots. The TOF positioning and 71-day run suggest it converts — otherwise a BOF-dominant brand would have killed it.
- **Test priority:** A (highest leverage: only sustained TOF in the corpus; any lift here expands the funnel the brand isn't building)
- **1-var test:** False-solution named. "Microblading" is one option. Test: "My dermatologist told me my brows weren't coming back. She was wrong." — authority + reversal, same sophistication-4 structure with a stronger implied proof.

---

### A4 — Mature Skin Persona ("Foundation Was Over For Me At 52")

- **Awareness stage:** solution-aware (knows Foundation fails; looking for the exception)
- **Sophistication:** 4
- **Primary emotion:** Recognition + empathy hijack (the hook names their age and their resignation)
- **Biases activated:** Peak-end rule (the worst moment of Foundation failure = trigger), age specificity (Hopkins: specific number qualifies the audience), triplet negation of failure modes
- **Format recommendation:** UGC_TESTIMONIAL
- **Visual cluster:** Outlier 94425813 ("10,000+ Women Over 50 Are Obsessed With This Foundation", UGC_TESTIMONIAL, score=81) is the only confirmed mature-skin video with a performance score. It sits visually distant from all BOF clusters. The "Foundation Was Over at 52" hook itself is not in the confirmed visual video set — likely running as image or unclassified format.
- **Hook (verbatim):** "I Thought Foundation Was Over For Me At 52"
- **Body anatomy (verbatim):** "For years, every foundation I tried would settle into my fine lines, turn orange by noon, and make me look older instead of younger. I'd accepted that foundation just wasn't for mature skin anymore. Then I discovered color-adapting technology that actually works WITH aging skin instead of against it. No settling. No oxidizing. No cakey texture. Within minutes, I looked 10 years younger—and it lasted all day."
- **Evidence base:** 6x across A4 variants ("at 52," "10,000+ over 50," "Why Women 50+ Are Choosing This Over Botox"). Morning flagged this as the brand's most psychologically dense archetype. Visual data adds: the mature-skin video (94425813) is a visual outlier — different production grammar from the urgency machine. It's a standalone creative investment.
- **Visual note (new):** The outlier position of 94425813 confirms mature-skin creative is a separate production system. Morning argued [BeautyBrand-A] is under-investing in A4; visual data confirms — one video asset in this archetype vs. 7+ assets in the BOF urgency machine.
- **Test priority:** A (highest-return underinvested archetype per morning's analysis; visual data confirms underinvestment is literal: one video)
- **1-var test:** Trigger age. Brand runs 52 as the anchor. Test 42 (perimenopause / first fine lines) and "After Three Kids" (life-event trigger, non-age). Finding the lower-bound of the "I thought it was over for me" frame expands addressable market.

---

### A5 — Expert Comparison Frame ("Beauty Expert Tests Top 5")

- **Awareness stage:** solution-aware
- **Sophistication:** 3 (editorial frame intentionally drops sophistication level to bypass ad fatigue)
- **Primary emotion:** Curiosity + trust transfer
- **Biases activated:** Authority (third-party expert), social proof (5-brand test), specificity ("30 days of testing," "Michelle Mason," "20 years of experience"), anchoring (named expensive competitors = [BeautyBrand-A] winning against Estée Lauder, Fenty, L'Oréal)
- **Format recommendation:** US_VS_THEM (editorial advertorial format, LEARN_MORE CTA)
- **Visual cluster:** INSUFFICIENT EVIDENCE — no expert-comparison video confirmed in the visual embedding set. The 5 US_VS_THEM ads in the corpus likely include A5 but their media_type may be image or unclassified.
- **Hook (verbatim):** "Beauty Expert Tests The Top 5 Foundations"
- **Body anatomy (verbatim):** "Michelle Mason, a beauty expert with 20 years of experience, tested 5 color-changing foundations. From Estée Lauder to Fenty Beauty. From L'Oréal Paris to Maybelline. She compared how well they cover age spots, redness, and fine lines – without that heavy mask effect women over 50 dread. After 30 days of testing, the results were shocking. 👉 Curious which foundation surprised her the most? Read the full test on Cosmetic Times."
- **Evidence base:** 3-5 ads at 38 days (original control). Brand is testing editorial frame vs testimonial frame. CTA is LEARN_MORE (the only non-SHOP_NOW in this archetype).
- **Visual note (new):** Visual data unavailable — cannot confirm whether A5 is video or image format. The LEARN_MORE CTA suggests advertorial landing page. Format likely static image or text-image carousel rather than video.
- **Test priority:** B (validate with delivery data; 38 days and only 3-5 ads = insufficient signal for scale recommendation)
- **1-var test:** Expert credential. "20 years of experience" is generic. Test: "Dermatologist Tests The Top 5 Foundations For Sensitive Skin Over 50" — clinical frame upgrades authority level and sharpens persona match.

---

### A6 — Scarcity + Mechanism BOF Engine (the conversion machine, not a creative archetype to copy)

- **Awareness stage:** most-aware
- **Sophistication:** 2-3
- **Primary emotion:** Urgency, FOMO, relief (the deal is finally here)
- **Biases activated:** Scarcity (explicit countdown, inventory numbers), social proof ("847 Orders in Last Hour"), loss aversion ("pay full price later"), bandwagon ("Now everyone else is buying it")
- **Format recommendation:** PROMO_DISCOUNT
- **Visual cluster:** Mega-clusters A and B (1.000 sim each, 7 ads per cluster) = 2 underlying Mother's Day video assets. Cluster D + E (8 video IDs, 3 video assets) = "Every spring" urgency video group. Cluster F (3 video IDs, 1 asset) = additional Mother's Day variant. Pair G (94107433 ↔ 95021611, 1.000 sim) = 1 underlying video re-used with a fresh urgency hook — NOT a parallel split (6-day launch gap distinguishes the two IDs).
- **Evidence base:** ~300+ ads. 76% of corpus is BOF/scarcity. This is not a creative archetype — it is the distribution system for the mechanism stories in A1-A5. Morning's analysis stands; visual data quantifies the production investment: ~6 underlying video assets running as 25+ video IDs, plus ~80+ image/unclassified variants on top.
- **Visual note (new):** Pair G reveals an asset re-use tactic: when "FINAL 287 BOTTLES" ages out (94107433 at 7 days), the same video is re-uploaded with a new urgency hook ("847 Orders in Last Hour," 95021611 at 1 day). This extends the life of a single video. Contrast with Pair H (genuine parallel copy-split: both IDs at 1 day active, different hooks) — which is a real head-to-head test. Pair G is sequential rotation; Pair H is the actual test.
- **Test priority:** C — hook and asset are saturated at scale. Any competitor entering this archetype fights [BeautyBrand-A]'s volume with no creative advantage. Do not copy.

---

## Near-Duplicate Cluster Summary Table

| Cluster | Ad IDs | Sim | Hooks running on this asset | Underlying assets | Visual implication |
|---|---|---|---|---|---|
| Mega-A | 94632731, 94790207, 94632824, 95020208, 94790208, 94790209, 95021639 | 1.000 | "Mom deserves more than another candle." (4x), "Our Biggest Sale Ever: Buy 1, Get 1 FREE" (3x) | 1 | Mother's Day video #1 — 7 ad IDs, 2 copy variants, 1 shoot |
| Mega-B | 94632737, 94790217, 95020213, 94790214, 94790215, 94632823, 95021634 | 1.000 | "Mom deserves more than another candle." (7x) | 1 | Mother's Day video #2 — 7 IDs, 1 copy variant |
| Cluster C | 94107397, 94107677, 94107726, 94107764 | 0.985-0.991 | "This is how busy moms do foundation" (4x, all score=91) | 1 | Best-performing non-promo video — 4 IDs, 1 copy, 1 shoot |
| Cluster D | 95020202, 95020218, 95020224 | 1.000 | "Every spring you buy a new foundation..." (3x) | 1 | Spring urgency video #1 |
| Cluster E | 95020212, 95020221, 95020244, 94425722, 94425759 | 1.000 within E-main; 1.000 within 94425722/759 pair; 0.933 D↔E | "Every spring..." (5x) | 2 (E-main + 94425722/759 pair) | Spring urgency videos #2 and #3 (94425722/759 pair at 1.000 to each other, 0.933 to rest of E) |
| Cluster F | 95020199, 95020201, 95020246 | 0.989-0.993 | "Mom deserves more than another candle." (3x) | 1 | Mother's Day video #3 |
| Pair G | 94107433 ↔ 95021611 | 1.000 | "FINAL 287 BOTTLES" (7 days) vs. "847 Orders in Last Hour" (1 day) | 1 | Asset re-use: same video re-uploaded with a different urgency hook (6-day gap between launches = sequential test, not parallel split) |
| Pair H | 95020211 ↔ 95020230 | 1.000 | "The viral skin-tone adapting foundation" vs. "After decades of settling..." | 1 | Direct copy-split test: social proof ("viral") vs. mechanism reframe |
| Pair I | 93373500 ↔ 93585264 | 0.893 | "The Lip Stain You've Been Looking For! 👄" (2x, both score=91) | 1 | Lip Stain creative — only high-performing non-urgency video pair |

**True visual concept count across 51 video ads: approximately 14-15 underlying productions.** Morning's effective creative count of "~35 distinct concepts" (text level) across 448 ads is more accurate than the raw ad count, but even 35 overstates video creative diversity. At the video level, it's ~14-15 concepts. The other 37 video ad rows are duplicate deliveries on those concepts.

---

## Anti-Signals (What NOT to Do Based on [BeautyBrand-A]'s Saturation Patterns)

1. **Do not pump 120 near-identical ads in 5 days on 2 video assets.** Mega-cluster A and B at 1.000 similarity = 14 ad IDs on 2 videos. At this multiplicity, you cannot learn which copy variant drives performance — delivery algorithms optimize toward the best early signal and consolidate spend, collapsing the test. If you're running copy splits, maximum 3-4 variants per video asset.

2. **Do not run 76% BOF with no TOF production pipeline.** [BeautyBrand-A] has 1 confirmed TOF archetype (A3, microblading reframe, 71 days) and zero confirmed new TOF video investments in the visual set. The mega-clusters are all BOF/scarcity. When the mechanism story saturates the addressable audience, there's no MOF or TOF creative to refill it from.

3. **Do not cycle urgency hooks on the same video without acknowledging the audience has seen the asset.** Pair G at 1.000 similarity shows "FINAL 287 BOTTLES" running for 7 days and then "847 Orders in Last Hour" relaunched on the same video 6 days later. Audiences who saw the first hook will recognize the video and discredit the new urgency claim. Asset re-use is fine; sequential urgency hook rotation on an asset that's already in the retargeting pool undermines the scarcity signal itself.

4. **Do not run SHOP_NOW on every ad.** 439/448 ads use SHOP_NOW. The 9 LEARN_MORE ads are the only ones with editorial/authority framing (A5 archetype). The brand has collapsed all formats to a single CTA, sacrificing the ability to run TOF traffic through an awareness → consideration → conversion path. This is a funnel structure failure, not a creative one.

5. **Do not use fake-specific urgency numbers repeatedly.** "FINAL 287 BOTTLES" appears 19x as the hook across 13+ days. "847 Orders in Last Hour" appears 17x. If the prospect sees either number more than once in the retargeting window, credibility collapses. Specificity-as-urgency only works once per impression frequency cycle.

6. **Do not adopt the "color-adapting formula" mechanism claim without a differentiated angle.** 12x "The viral skin-tone adapting foundation" + ~50 mechanism body copy references = [BeautyBrand-A] has burned this claim into the market at scale. Any competitor entering with the same mechanism claim fights [BeautyBrand-A]'s established position. The steal value is in the hook scaffolds (A2, A4), not the mechanism claim itself.

> **Standalone rule for any competitor in this market:** **Steal the hook scaffolds (A2, A4, A7); do not steal the mechanism claim.** The "color-adapting formula" is burned into the market at impression saturation; a competitor entering with the same mechanism fights an entrenched position with zero differentiation. Hook structure is portable. Mechanism IP is not — once it's saturated, it belongs to whoever scaled it first.

---

## Synthesis: What This Run Reveals That Morning's Didn't

> **Standard text-based ad spy tools report this competitor as 51 distinct video ads. Temporal visual embeddings reveal 14–15 underlying productions. The 36+ row delta is the entire moat — and every finding below depends on it.**

### Finding 1: The video library is 14-15 concepts, not 51 (or 35)

Morning correctly identified ~35 distinct creative concepts at the text level. Visual embedding data reduces the video-specific concept count further: 51 video ad rows resolve to ~14-15 underlying productions. The brand's video creative investment is dramatically smaller than the ad count implies. This matters for competitive positioning: [BeautyBrand-A]'s apparent creative diversity is an illusion of delivery volume, not production volume.

### Finding 2: The copy-split tests are visible and named

One confirmed direct copy-split test and one confirmed sequential urgency hook rotation:
- **Pair H** (1.000 sim, both IDs at 1 day active): "The viral skin-tone adapting foundation" vs. "After decades of settling for 'close enough' shades..." — social proof ("viral") vs. mechanism reframe on the same foundation demo video. This is a genuine parallel head-to-head test.
- **Pair G** (1.000 sim, 6-day launch gap): "FINAL 287 BOTTLES" (7 days active) → "847 Orders in Last Hour" (1 day active) — the same video re-uploaded with a refreshed urgency hook as the original aged. Sequential rotation, not a split test.

These are real tests. Morning couldn't see them without visual data — the hooks appear in different rows with different ad IDs. Visual similarity reveals they share one asset. Which hook wins is the most actionable intelligence [BeautyBrand-A] is currently generating. Check delivery/spend data per ad ID to see which one scaled.

### Finding 3: Cluster C ("busy moms") is the best-performing non-urgency video and it's one production

Four ads, all score=91, all identical visual asset, all 7 days active. "This is how busy moms do foundation" is the highest-performing mechanism concept in the non-promo video stack. Morning's text scan identified it correctly; visual data confirms the brand made exactly one video for this angle and has not iterated on it. A 91 score with 4 copy-identical variants on one video is a signal that the hook is working — but the brand has not yet tested any copy variations. The next test is the copy variant, not a new video shoot.

### Finding 4: The Mother's Day BOGO is 3 video assets, not 120 creative decisions

Morning called the 120-ad Mother's Day burst "the most aggressive single-event saturation in this competitive set." That's accurate at the delivery level. At the creative level, it's 3 video assets (Mega-A, Mega-B, Cluster F) running as 18+ video IDs, plus ~100+ image/unclassified variants. The creative bet was tiny (3 shoots, 2 of which may be the same video at different grades given Mega-A/B being separate 7-ad clusters). The media buy was enormous. This is the operational signature of a brand that has de-coupled creative production from media volume — they can run 120 ads off 3 videos because the copy and delivery system does the work.

### Finding 5: Visual outlier 94425813 is the only mature-skin video investment — and it's isolated

"10,000+ Women Over 50 Are Obsessed With This Foundation" (score=81, UGC_TESTIMONIAL) sits as a visual outlier — different production grammar from everything else. Morning argued [BeautyBrand-A] is under-investing in the mature-skin archetype. Visual data confirms: one video asset for A4 vs. 6 assets for the BOF urgency machine. The gap is not copy — it's production investment. If a competitor wanted to attack [BeautyBrand-A] on the mature-skin segment, they would be entering against a single video and 6 image/text variants, not a fortified cluster.

---

## Top Angles to Test (Ranked)

**1. Busy moms / time-poor (Cluster C, score=91) — copy variation on a proven asset**
The "This is how busy moms do foundation" video is one production at 91 performance running 4 copy-identical ads. The hook is validated. The next step is NOT a new video shoot — it's copy variation. Test: (a) persona swap ("This is how working women do foundation"), (b) mechanism lead ("This foundation starts white and reads your skin while you're pouring your coffee"), (c) conflict heightening ("Other foundations give you 6 steps. This one does it while you're not looking."). Zero production cost to test. Highest ROI move in the corpus.

**2. Mature skin / "Foundation Was Over For Me" — video investment in an under-defended segment**
One video (94425813, score=81) against a segment morning identified as A4's strength. A competitor making 2-3 videos for this archetype runs against one. The hook scaffold ("I Thought [Category] Was Over For Me At [Age]") is portable. Build 3 variations: 52 (current), 42 (perimenopause onset), "after chemo" (high-emotion, unexplored trigger). None of these require new mechanism copy — the mechanism body from morning's A4 analysis transfers unchanged.

**3. Pair H split winner — steal the mechanism or social proof hook based on which scales**
Track delivery data on 95020211 ("The viral skin-tone adapting foundation") vs. 95020230 ("After decades of settling..."). Whichever is generating more impressions and conversions tells you whether the market for this foundation is buying the "viral" frame or the "mechanism reframe" frame. That's the signal for which hook to enter with in competitive creative, not [BeautyBrand-A]'s mechanism language (which is saturated) but the psychological frame their audience actually responds to.

---

## Cross-Reference: [BeautyBrand-A] vs. [BeautyBrand-B] Visual Production Comparison

| Dimension | [BeautyBrand-A] | [BeautyBrand-B] |
|---|---|---|
| Video ads embedded | 51 | 23 |
| Underlying visual concepts | ~14-15 | ~4-6 |
| Near-duplicate threshold (≥0.95 sim) | 7 clusters | 2 clusters (B and C) |
| Best-performing non-promo video | Cluster C, "busy moms," score=91 | Cluster A, mechanism/demo hub, 0.92-0.95 sim |
| Direct copy-split tests confirmed | 1 (Pair H) + 1 sequential urgency rotation (Pair G) | 3 (Clusters B and C + Cluster A variants) |
| Mature-skin video investment | 1 video outlier | 1 production template (Cluster A, ~6 ads) |
| BOF urgency video investment | 6 assets running as 25+ video IDs | 1 paired BFCM asset (Cluster D) |
| Sophistication ceiling in video | 3-4 (Cluster C at soph 3; Pair H A2 hook at soph 4) | 4-5 (mechanism reframe cluster) |

The production reality comparison: [BeautyBrand-B] concentrates its video investment in mechanism demonstration (one high-sim cluster running all arm product concepts). [BeautyBrand-A] concentrates its video investment in urgency delivery (6 assets for BOF) with mechanism and persona concepts at the periphery. [BeautyBrand-B]'s video ROI is mechanism-driven; [BeautyBrand-A]'s video ROI is scarcity-driven.

---

*Analysis method: competitor-frame intelligence against GetHookd scrape (n=448 after PetLab filter) + Marengo 3.0 visual embeddings (n=51 video ads). No customer voice data available — all signals are proxy from marketer copy and ad structure. Full VOC analysis requires reviews, comments, or support transcript corpus. Visual cluster data sourced from pre-computed similarity matrix [internal path redacted].*
