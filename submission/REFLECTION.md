# Reflection — Day 17 (≤ 200 words)

Answer briefly, in your own words. This is graded on reasoning, not length.

1. **The flywheel.** Day 13 emitted agent traces; today you turned them into an
   eval set and DPO pairs that Day 22 will train on. Which step in
   `traces → Bronze → datasets` would break most silently in production if you
   got it wrong — and how would you detect it?

2. **Decontamination.** Your run dropped 2 of 3 preference pairs because their
   prompts were in the eval set. What concretely goes wrong if you *skip* this
   step and train on those pairs? How would the lie show up in your metrics?

3. **Point-in-time.** The naive join leaked a future `lifetime_spend` into the
   training row. Describe one feature in a system you know that would be
   dangerous to join without an `ASOF`/point-in-time guard.

4. **Graph vs vector.** From `kg_demo.py`, name one question the knowledge graph
   answers well that flat chunk retrieval (`embed.py`) would struggle with, and
   one where the graph is overkill.

**1. The flywheel — which step breaks most silently?**
`build_preference_pairs` relies on exact prompt string matching (`_norm`) to pair ok vs error turns. In production, the same question may be phrased slightly differently ("Can I return..." vs "Can you return..."), so the pairing silently produces fewer DPO candidates than expected — no error, just empty output. Detect by alerting when `len(pairs)` drops below a threshold relative to total traces in a window.

**2. Decontamination — what goes wrong if skipped?**
The eval set measures generalization to holdout prompts. If a prompt appears in both eval and training, the model has effectively seen the answer during training. Evaluation metrics (accuracy, reward score) overestimate real-world performance — the lie shows up as a suspicious gap between high eval scores and poor production behavior.

**3. Point-in-time — one dangerous feature to join without ASOF?**
In a recommendation system, "user's total purchases this month" — if computed naively at prediction time using the latest snapshot, you might include purchases that happened *after* the recommendation was served. This inflates apparent model accuracy and hides the real causal effect of recommendations.

**4. Graph vs vector — one good KG question, one overkill.**
Good: "Where does a widget ship from?" — needs 2 hops (widget → accessory → Hanoi). Vector RAG fails because no single chunk contains both facts.
Overkill: "Is a widget returnable?" — single fact in one sentence, a simple keyword lookup or 1-chunk retrieval answers it correctly, no graph traversal needed.
