## Proposed change

The dominant failure pattern is **tier-structure drift**: free/open tiers smuggled into the three-tier slot, ambiguous flagship designation, and flagship-protection applied to the wrong anchor. All four of the top gaps collapse into one root cause — the skill never forces explicit flagship designation, so when the offering has a free tier or an obvious high-end anchor, the model improvises and the Pricing-Anchor and flagship-protection rules lose their referent. A surgical fix to Part 3 that (a) reserves the three slots for *paid* tiers, (b) requires naming the flagship explicitly, and (c) relocates free/open offerings to a separate funnel line resolves the cascade without rewriting the skill.

```diff
### Part 3 — Three Tiers + Build-Your-Own

-Three packages. Not two. Not five. Use Lite/Core/Premium, or rename in the brand's vocabulary (Foundation/Signature/Elite, Studio Lite/Core/Premium). For each tier:
+Three **paid** packages. Not two. Not five. Use Lite/Core/Premium, or rename in the brand's vocabulary (Foundation/Signature/Elite, Studio Lite/Core/Premium). For each tier:
 
 - **Configuration** — level on each dimension
 - **Positioning line** — one sentence: who it's for, what they get
 - **Pricing logic** — what the price is anchored against (see Pricing-Anchor Rule below)
 
+**Flagship designation (required):** Mark exactly one of the three tiers as *(flagship)* in the output. The flagship is the anchor tier — the other two tiers' prices and the BYO ceiling/floor are justified *relative to it*. Default to Core as flagship unless the offering's economics clearly point elsewhere (e.g., a high-ticket embed where Premium anchors). Never leave flagship ambiguous; never designate two.
+
+**Free / open / community tiers are not one of the three.** If the offering includes a free Open Core, community edition, or lead-magnet tier, list it on a single separate line *below* the three paid tiers as `Funnel entry — [name]: free, [what it unlocks]`. It does not consume a tier slot and is not part of BYO math.
+
 Then a **Build-Your-Own framework**:
 
 - **Base price** (typically Lite) + **per-dimension upgrade pricing**
 - **Floor** (minimum viable) and **Ceiling** (above which auto-route to Premium or custom)
 - **Dependencies the configurator must enforce**
-- **Flagship-protection rule:** the BYO sum to reach each tier's configuration must price *above* that tier's flagship — flagships must remain the rational discount.
+- **Flagship-protection rule:** the BYO sum to reach the *designated flagship's* configuration must price strictly above the flagship's price — the flagship must remain the rational discount vs. assembling its parts. The other two tiers must also sum-above their own price, but the flagship is the load-bearing constraint.
```

This also implicitly tightens the Self-Check (flagship designation is now a structural requirement, catchable on review) without needing a second edit.