# FIRE vs Beta Reputation System: Comparison

> **Issue:** #4 · **Researcher:** Nicolas · **Status:** DRAFT v0.2 (18 Nov 2026), awaiting review by Ken
> **Related pages:** [[Beta Reputation System|Beta-Reputation-System]] · [[FIRE Trust and Reputation Model|FIRE-Trust-and-Reputation-Model]] · [[Investigate Existing Trust Algorithms and Fault Analysis|Investigate-Existing-Trust-Algorithms-and-Fault-Analysis]]
> Detailed evidence and citations are on the two algorithm pages. This page compares them and highlights relevance to our project. Labels follow those pages: [SRC] from the papers; [INF] our reasoning; [PROP] our proposals.

## 1. At a glance

| | Beta Reputation System (Jøsang and Ismail 2002) | FIRE (Huynh, Jennings and Shadbolt 2006) |
|---|---|---|
| Original setting | E-commerce marketplaces, with a **central** feedback centre [SRC] | **Open, decentralised** multi-agent systems [SRC] |
| Core idea | Count positive and negative evidence. Trust is the Beta posterior mean [SRC] | Combine four sources (direct experience, role rules, witnesses, certified references) through weighted means [SRC] |
| Trust scale | E in [0, 1], or Rep in [−1, 1] | T in [−1, 1] |
| Uncertainty | From evidence *quantity*: u = 2/(r+s+2) [SRC] | Reliability from evidence *quantity and consistency* (Eqs. 2–4) [SRC] |
| Third-party information | Combined by addition; discounted by the provider's reputation [SRC] | Witness referral network plus self-held references, weighted only by recency [SRC] |
| Handling of liars | Discounting only. Filtering added later by Whitby et al. [SRC / SRC-partial] | **Assumes all agents are honest** (Assumption 2) [SRC] |
| Changing behaviour | Forgetting factor λ, based on *sequence position* [SRC] | Exponential decay by *rating age*; keeps only the last H ratings [SRC] |
| Cold start | Neutral prior (E = 0.5) for everyone [SRC] | No value for complete newcomers; CR and RT can cover partly [SRC] |
| Parameters | Few: λ, and optionally the weight w | Many: W_K, γ_K, λ, H, n_BF, n_RL, all hand-set [SRC] |
| Computation and communication | O(1) update; one feedback message per interaction [INF] | O(H) per component; WR may need many referral messages per evaluation [INF] |
| Evaluation in the original paper | Analytical examples only, with no adversaries [SRC] | Simulation against NoTrust and SPORAS, including dynamic environments, but no liars [SRC] |
| Known attack results | BRS was among five systems attacked by Kerr and Cohen (2009). They conclude every tested system was vulnerable to at least one attack [SRC-checked] | No attack study found yet (not searched) |

## 2. Same scenario, both models

*This is our illustration, computed in Python; it is not from either paper.* Each history has 10 outcomes, one per round (+1 good, −1 bad). Both models are shown on the [−1, 1] scale: BRS Rep (Eq. 6) and FIRE's interaction-trust component only (λ = −5/ln 0.5, H = 10). The "+1 fresh bad" columns show the effect of adding one new negative rating, for example an honest worker misjudged because of stale information.

| History | BRS λ=1 | BRS λ=0.9 | FIRE-IT | +1 fresh bad: BRS λ=1 | +1 fresh bad: BRS λ=0.9 | +1 fresh bad: FIRE-IT |
|---|---|---|---|---|---|---|
| 8 good, then 2 bad | 0.500 | 0.319 | 0.354 | 0.385 | 0.163 | 0.093 |
| 2 bad, then 8 good | 0.500 | 0.573 | 0.787 | 0.385 | 0.383 | 0.556 |

*This history differs from the worked example on the FIRE page, which is why that page shows different numbers (0.520 → 0.087).*

**Reading the table [INF]:**
- BRS with λ = 1 ignores *when* things happened, so both histories give the same score.
- Recency-sensitive versions, i.e. BRS with λ < 1 and FIRE, track recent behaviour. FIRE does so most strongly with its default 5-round half-life.
- The same sensitivity means **a single fresh misjudgement costs an honest worker more** under FIRE (0.354 → 0.093) than under BRS with λ = 1 (0.500 → 0.385).

This is the central trade-off for our staleness question. Responsiveness to genuine change and robustness to mistaken judgements pull in opposite directions. Neither model separates the two causes.

## 3. Key differences that matter for our project

1. **Architecture fit.** FIRE was designed to be decentralised. BRS was published with a central centre, although its additive evidence combines easily without one [SRC; INF].
2. **Dishonest third parties.** Both are weak as published. BRS at least discounts sources by reputation, and later filtering exists. FIRE (2006) assumes honest witnesses outright [SRC].
3. **Staleness.** Neither represents the age of the *information* a judgement was based on. FIRE's time-based decay is order-independent, which helps with delayed or reordered feedback. BRS's sequence-based λ is order-dependent [SRC; INF].
4. **Self-presented evidence.** FIRE's Certified Reputation, where workers carry signed references, fits a pull model naturally, but it is biased upwards by design [SRC; PROP].
5. **Simplicity vs richness.** BRS is easier to analyse and explain. FIRE gives richer estimates but has many hand-tuned parameters and higher communication cost [SRC; INF].

## 4. Suggested common fault scenarios for the comparison with Ken

To compare all four algorithms (BRS, FIRE, EigenTrust, PeerTrust) fairly, inject the same faults:

- Bad-service workers.
- Lying feedback providers, alone and colluding.
- Oscillating behaviour.
- Re-entry and whitewashing.
- Delayed or reordered feedback.
- Honest workers judged on stale information.
- Crash and churn.

Measure:

- False-positive distrust.
- Detection time.
- Task success.
- Messages per evaluation.

**No results yet.**

## References

- Jøsang, A. and Ismail, R. 2002. The Beta Reputation System. In: *Proceedings of the 15th Bled Electronic Commerce Conference, Bled, Slovenia*. Available from: https://aisel.aisnet.org/bled2002/41
- Huynh, T.D., Jennings, N.R. and Shadbolt, N.R. 2006. An integrated trust and reputation model for open multi-agent systems. *Autonomous Agents and Multi-Agent Systems*. **13**(2), pp.119–154. https://doi.org/10.1007/s10458-005-6825-4
- Kerr, R. and Cohen, R. 2009. Smart cheaters do prosper: defeating trust and reputation systems. In: *Proceedings of AAMAS 2009, Budapest*. pp.993–1000.
- Whitby, A., Jøsang, A. and Indulska, J. 2004. Filtering out unfair ratings in Bayesian reputation systems. In: *Proceedings of the 7th International Workshop on Trust in Agent Societies, New York*.
