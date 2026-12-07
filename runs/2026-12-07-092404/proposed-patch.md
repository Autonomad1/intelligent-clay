## Proposed change

The dominant failure pattern across all three runs is **shipping blueprints that violate the skill's own hard rules** — flagship-protection math that explicitly fails, pricing-anchor tokens contradicted by fabricated $ figures, orphaned atoms that never land in a dimension, follow-up menus offering 2–3 options instead of one, and preambles that lampshade instead of stub. The Self-Check section exists but is a vague prose sweep ("Atoms truly atomic?") that doesn't force a pass/fail gate on the specific rules being violated. Converting Self-Check into an explicit **blocking checklist with a repair-before-ship instruction** would catch all of these in one edit. If a check fails, the fix is to repair the artifact, not footnote the failure.

```diff
## Self-Check Before Responding

- Atoms truly atomic? Part 2 in table form with dependencies? Three tiers + BYO (or existing-tier overlay)? Each tier has configuration + positioning + pricing logic anchored, not just $? BYO has floor, ceiling, configurator dependencies, flagship-protection rule? Domain-specific dimensions added if needed? Stayed structural — no marketing or positioning drift?
+ Run this as a blocking checklist. **If any item fails, repair the artifact before sending — do not ship with a known violation and a footnoted fix.**
+
+ 1. **Flagship-protection math.** For each tier, sum the BYO upgrades needed to reach that tier's configuration. Sum MUST exceed tier price — including Lite. If any tier fails, raise BYO per-dimension prices until all three pass, then re-render the BYO table.
+ 2. **Anchor consistency.** If the preamble declares placeholder tokens, the entire Parts 2–3 output uses tokens (+$A/+$B/+$C) — zero specific $ figures anywhere, including "typical" or "benchmark" ranges in pricing-logic prose. If using $ figures, no vague-input preamble appears. Pick one lane.
+ 3. **No orphaned atoms.** Every atom in Part 1 appears in at least one tier configuration OR one BYO dimension. If an atom has no home, either add a dimension for it or cut it from Part 1.
+ 4. **Preamble discipline.** Concrete-$ input → no preamble at all. Vague input → exactly the one-line assumption stub from the Vague-input preamble spec. No meta-explanation of methodology, no "anchor prices use…" prose.
+ 5. **Follow-up menu = exactly one option**, chosen for this specific context. Not two. Not a menu.
+ 6. **Structural sanity.** Atoms atomic (not phases), Part 2 is a table with dependencies, three tiers + BYO (not two, not five), each tier has configuration + positioning + pricing logic, BYO has floor + ceiling + dependencies + flagship-protection rule, domain-specific dimensions invented where standard six fall short, no marketing/positioning drift.
```