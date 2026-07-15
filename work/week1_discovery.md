# Week-1 discovery — Content type carries its own CTR signal, on top of ranking position

**Question I tested:** Is click-through rate (CTR) essentially just a function of ranking
position, or does the *type* of content matter even when pages sit at the same position?

**What I did:** Using the 30,000-row anonymized starter sample, I kept only pages with real
exposure (`impressions_90d >= 100`), then grouped by `position_tier` x `content_type` and
compared mean CTR *within* each tier. I dropped any group with fewer than 30 rows so small
cells couldn't masquerade as a signal, and reported the row count (n) next to every number.

**What I observed:** In all three tiers where every content type had enough rows to judge —
`striking`, `page_1`, `page_3_5` — `comparison article` pages had the **lowest** mean CTR of
the three types, every time:

| position tier | comparison | keyword | feedly |
|---|---|---|---|
| striking | **0.147** (n=76) | 0.256 (n=5,752) | 0.358 (n=75) |
| page_1 | **0.141** (n=226) | 0.346 (n=8,186) | 0.905 (n=221) |
| page_3_5 | **0.094** (n=63) | 0.143 (n=5,954) | 0.166 (n=41) |

*(CTR values are x100 percentages, so these are relative comparisons, not literal click
percentages. `deep` and `top_3` tiers had only one content type above the 30-row floor, so no
within-tier comparison was possible there.)*

**Reading it honestly:** This is an **observed, directional** pattern in one portfolio's
snapshot — content type is *associated with* CTR after holding position roughly constant. It is
not evidence that changing a page's type would change its CTR, and it says nothing about
Google's ranking algorithm. The consistency across three independent tiers is what makes it
more than noise.

**Why it might matter:** If comparison-format pages under-click even at good positions, ranking
them higher may be the wrong lever — the click gap points at the *result presentation*
(title/snippet/format), which is worth a closer look before any refresh decision.

*Source: `notebooks/01_first_look_and_discovery.ipynb`, Section 3. Every number is computed
live from `data/raw/content_refresh_anonymized.csv`.*
