# Beta Reputation System (BRS)

> **Issue:** #4 — Investigate Existing Trust Algorithms and Fault Analysis
> **Researcher:** Nicolas (NicolasIssa1)
> **Status:** DRAFT v0.3 (18 Nov 2026). Self-reviewed by Nicolas; awaiting review by Ken. Not reviewed by the supervisor.
> **Scope:** Task #4 only. Section H briefly discusses pull-queue relevance (part of the shared structure agreed with Ken). Architecture design belongs to Task #5 (Rida and NicHarney).
> **Related pages:** [[FIRE Trust and Reputation Model|FIRE-Trust-and-Reputation-Model]] · [[FIRE vs Beta Reputation System comparison|FIRE-vs-Beta-Reputation-System-Comparison]] · [[Investigate Existing Trust Algorithms and Fault Analysis|Investigate-Existing-Trust-Algorithms-and-Fault-Analysis]] · EigenTrust and PeerTrust pages (Ken, to follow)

**Evidence labels used on this page**

| Label | Meaning |
|---|---|
| **[SRC]** | Stated or shown in the cited source, which I have read in full |
| **[SRC-checked]** | The full text was accessed and the specific claim was checked against it, but the whole paper was not read closely |
| **[SRC-partial]** | From a source where I have only read the abstract or a secondary summary. Must be checked before the scoping document |
| **[INF]** | My reasoning from the equations or sources. Not stated by the authors |
| **[PROP]** | Our proposed adaptation. Not a property of the original algorithm |

---

## Summary (one paragraph)

The Beta Reputation System keeps two numbers about every agent: **r**, the amount of positive evidence, and **s**, the amount of negative evidence. It treats them as the parameters of a Beta probability distribution. Its estimate of "the probability that this agent's next interaction will be good" is **(r+1)/(r+s+2)**. Feedback from several sources is combined by **adding** their (r, s) pairs. Feedback from less-trusted sources is **discounted**, and old evidence can be **forgotten** with a decay factor λ. BRS is simple, cheap, and statistically motivated (see the qualification in E). However, the original paper assumes authenticated identities and a central feedback-collection centre, and it treats every negative outcome identically. In particular, it **cannot tell a dishonest agent apart from an honest agent whose information was stale**. That gap is central to our project.

---

## A. Original academic source

| Field | Detail |
|---|---|
| Title | *The Beta Reputation System* |
| Authors | Audun Jøsang and Roslan Ismail (both Queensland University of Technology) |
| Year | 2002 |
| Venue | Proceedings of the 15th Bled Electronic Commerce Conference, *e-Reality: Constructing the e-Economy*, Bled, Slovenia, 17–19 June 2002 |
| Stable URL | AIS eLibrary record: https://aisel.aisnet.org/bled2002/41 |
| Author copy (read in full) | https://www.mn.uio.no/ifi/english/people/aca/josang/publications/ji2002-bled.pdf (14 pages) |
| DOI | **None.** The AIS eLibrary record shows no DOI, so please don't invent one. |

**Suggested citation (Leeds Harvard):**
Jøsang, A. and Ismail, R. 2002. The Beta Reputation System. In: *Proceedings of the 15th Bled Electronic Commerce Conference: e-Reality: Constructing the e-Economy, 17–19 June 2002, Bled, Slovenia*. [Online]. Available from: https://aisel.aisnet.org/bled2002/41

*Note:* the AIS eLibrary record lists Ismail as first author, but the paper itself lists **Jøsang first**. The citing papers checked so far (e.g. Teacy et al. 2006; Kerr and Cohen 2009) also use "Jøsang and Ismail", so follow the paper.

---

## B. Background and motivation [SRC]

- **Problem.** In e-commerce, strangers transact without traditional enforcement such as contracts, courts, or long-term relationships. Reputation creates a "shadow of the future", meaning that past behaviour affects future opportunities. This gives agents an incentive to behave well.
- **Original environment.** Online marketplaces in the style of eBay, with human buyers and sellers rating each other after transactions.
- **Motivating failures the authors cite:**
  - Identity changes can erase bad feedback.
  - People often don't leave feedback, and negative feedback is especially hard to collect.
  - Honest feedback is hard to guarantee.
  - Reputation can be "cashed in": the paper cites an eBay case in which fraudsters had built good ratings partly by rating each other.
- **Why it was proposed.** The authors argue that most earlier reputation engines were "intuitive and ad hoc". BRS gives the aggregation a firm basis in statistics (Bayesian updating of a binary event).
- **Scope.** The paper separates the reputation **engine** (the calculation) from the **propagation mechanism** (how values are moved and stored). It contributes only the engine. It describes a **centralised** architecture, with one feedback-collection centre *C*. It states that BRS *can* be adapted to a decentralised setting but gives no design for doing so.

---

## C. How the algorithm works

### C.1 Intuition first

Treat each interaction with agent *T* as a coin flip. "Heads" means the interaction went well. You want to know the coin's bias *p*, but you have seen only a few flips. The Beta distribution is the standard way to represent your belief about *p* after seeing *r* heads and *s* tails:

- After **0** observations you know nothing, so every value of *p* is equally likely (uniform prior).
- After **7 good and 1 bad** you believe *p* is probably high (around 0.8), but you're not certain.
- After **700 good and 100 bad** you have the same ratio but are far more certain.

BRS uses the **mean** of this distribution as the reputation score. It updates by counting.

### C.2 Equations (numbered exactly as in the original paper) [SRC]

*Verification.* Each equation was transcribed from the original PDF (pages 3–12). As an independent check, I recomputed the paper's closed-form results (Eqs. 16–21) by applying the basic definitions (Eqs. 6, 7, 10, 13, 15) step by step for n = 0…50 and every parameter value the paper uses. All of them matched. This confirms the transcription of Eqs. 10, 13 and 15 in particular.

**Eq. 1. Beta probability density function**

$$
f(p \mid \alpha, \beta) = \frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\,\Gamma(\beta)}\; p^{\alpha-1}(1-p)^{\beta-1}, \qquad 0 \le p \le 1,\ \alpha > 0,\ \beta > 0
$$

(The paper adds a restriction: $p \ne 0$ if $\alpha < 1$, and $p \ne 1$ if $\beta < 1$.)

**Eq. 2. Expected value**

$$
E(p) = \frac{\alpha}{\alpha+\beta}
$$

**Eq. 3. Mapping from observations to parameters**

$$
\alpha = r + 1, \qquad \beta = s + 1, \qquad r, s \ge 0
$$

**Eq. 4. Reputation function** (Definition 1)

$$
\varphi(p \mid r^X_T, s^X_T) = \frac{\Gamma(r^X_T + s^X_T + 2)}{\Gamma(r^X_T + 1)\,\Gamma(s^X_T + 1)}\; p^{\,r^X_T}(1-p)^{\,s^X_T}
$$

**Eq. 5. Expected value of the reputation function**

$$
E\big(\varphi(p \mid r^X_T, s^X_T)\big) = \frac{r^X_T + 1}{r^X_T + s^X_T + 2}
$$

**Eq. 6. Reputation rating** (Definition 2). This rescales Eq. 5 to the range [−1, +1], with 0 meaning neutral.

$$
\mathrm{Rep}(r^X_T, s^X_T) = \Big(E\big(\varphi(p \mid r^X_T, s^X_T)\big) - 0.5\Big)\cdot 2 = \frac{r^X_T - s^X_T}{r^X_T + s^X_T + 2}
$$

**Eq. 7. Combining feedback** (Definition 3, operator ⊕)

$$
r^{X,Y}_T = r^X_T + r^Y_T, \qquad s^{X,Y}_T = s^X_T + s^Y_T
$$

The ⊕ operator is commutative and associative. The paper says it requires **independence**: the same reputation function must not be counted twice.

**Eq. 8. Belief discounting in Jøsang's opinion model** (Definition 4)

An opinion is $\omega = (b, d, u)$, where *b* is belief, *d* is disbelief, *u* is uncertainty, and $b + d + u = 1$.

$$
b^{X:Y}_T = b^X_Y\, b^Y_T, \qquad d^{X:Y}_T = b^X_Y\, d^Y_T, \qquad u^{X:Y}_T = d^X_Y + u^X_Y + b^X_Y\, u^Y_T
$$

**Eq. 9. Mapping between (r, s) and an opinion**

$$
b = \frac{r}{r+s+2}, \qquad d = \frac{s}{r+s+2}, \qquad u = \frac{2}{r+s+2}
$$

**Eq. 10. Reputation discounting** (Definition 5, operator ⊗). This applies to *T*'s reputation as reported by *Y* and then discounted by *X*'s view of *Y*:

$$
r^{X:Y}_T = \frac{2\, r^X_Y\, r^Y_T}{(s^X_Y + 2)(r^Y_T + s^Y_T + 2) + 2 r^X_Y}, \qquad
s^{X:Y}_T = \frac{2\, r^X_Y\, s^Y_T}{(s^X_Y + 2)(r^Y_T + s^Y_T + 2) + 2 r^X_Y}
$$

The ⊗ operator is associative but **not commutative**, so the order of a chain matters.

**Eq. 11. Accumulated feedback** from a sequence *Q* of *n* feedback tuples about *T*

$$
r^Q_T = \sum_{i=1}^{n} r^Q_{T,i}, \qquad s^Q_T = \sum_{i=1}^{n} s^Q_{T,i}
$$

**Eq. 12. Forgetting factor λ**

$$
r^Q_{T,\lambda} = \sum_{i=1}^{n} r^Q_{T,i}\,\lambda^{\,n-i}, \qquad s^Q_{T,\lambda} = \sum_{i=1}^{n} s^Q_{T,i}\,\lambda^{\,n-i}, \qquad 0 \le \lambda \le 1
$$

Setting λ = 1 means nothing is forgotten. Setting λ = 0 means only the latest feedback counts. **The order in which feedback is received matters.**

**Eqs. 13–14. Recursive form**, so the full history need not be stored:

$$
r^{Q(i)}_{T,\lambda} = r^{Q(i-1)}_{T,\lambda}\,\lambda + r^Q_{T,i}, \qquad s^{Q(i)}_{T,\lambda} = s^{Q(i-1)}_{T,\lambda}\,\lambda + s^Q_{T,i}
$$

The final values are $r^Q_{T,\lambda} = r^{Q(n)}_{T,\lambda}$ and $s^Q_{T,\lambda} = s^{Q(n)}_{T,\lambda}$.

**Eq. 15. Single-value feedback.** Feedback is given as $v \in [-1, 1]$ with weight *w*:

$$
r = \frac{w(1+v)}{2}, \qquad s = \frac{w(1-v)}{2}, \qquad r + s = w
$$

The weight *w* can scale with the importance of the transaction. A weight of zero is equivalent to giving no feedback.

**Eqs. 16–21** are closed-form results for the paper's illustrative examples A–E (see C.4). Two are worth knowing:

- **Eq. 19.** For $n$ feedbacks of $v = 1$, $w = 1$, and $\lambda \ne 1$, the rating is $\mathrm{Rep} = \dfrac{1-\lambda^n}{3-2\lambda-\lambda^n}$. As $n$ grows, this tends to a maximum of $\dfrac{1}{3-2\lambda}$. For example, λ = 0 gives a maximum of **1/3**. **λ caps the best reputation an agent can ever achieve.**
- **Eq. 18.** Discounting by a highly trusted provider, with $(r^C_X, s^C_X) = (1000, 0)$, is practically the same as no discounting. A provider with $(0, 0)$ has **no influence at all**.

### C.3 Variable glossary

| Symbol | Meaning |
|---|---|
| $p$ | Unknown probability that the target's next interaction is "good" (the quantity being estimated) |
| $\alpha, \beta$ | Beta distribution parameters ($\alpha = r+1$, $\beta = s+1$) |
| $\Gamma(\cdot)$ | Gamma function (generalised factorial: $\Gamma(k) = (k-1)!$ for integer $k$) |
| $T$ | Target entity being rated (subscript) |
| $X, Y$ | Agents providing feedback (superscript), so $r^X_T$ is "what *X* says about *T*" |
| $C$ | Feedback-collection and reputation-rating centre (the central server in the original architecture) |
| $r^X_T$ | (Possibly fractional) amount of positive feedback about *T* from *X* |
| $s^X_T$ | (Possibly fractional) amount of negative feedback about *T* from *X* |
| $\varphi(p \mid r, s)$ | Reputation function, i.e. the full Beta pdf |
| $E(\varphi)$ | Expected probability of a good interaction, in [0, 1] |
| $\mathrm{Rep}$ | Reputation rating, in [−1, +1], with 0 meaning neutral |
| $b, d, u$ | Belief, disbelief, uncertainty (Jøsang's opinion), with $b+d+u=1$ |
| ⊕ | Combine operator (Eq. 7) |
| ⊗ | Discount operator (Eq. 10) |
| $Q$, $n$, $i$ | Sequence of feedback tuples, its length, and the index (older feedback has smaller *i*) |
| $\lambda$ | Forgetting factor, in [0, 1] |
| $v$ | Single-value feedback, in [−1, +1] |
| $w$ | Feedback weight (normalisation weight), with $w = r + s$ |

### C.4 What the paper itself demonstrates [SRC]

Section 3 of the paper contains **illustrative analytical examples** (A–E), not empirical experiments with real data or adversaries:

| Example | What is varied | Finding |
|---|---|---|
| A | Weight *w* | Higher *w* means the rating approaches +1 faster. With *w* = 0 the rating never moves. |
| B | Feedback value *v* | The rating stabilises quickly. It tends to +1 for v = 1 and to −1 for v = −1. |
| C | Discounting | Feedback from weakly reputed providers moves the rating less. A (0, 0) provider has no effect. |
| D | λ | λ sets the maximum achievable rating (1/3 when λ = 0). |
| E | v switches from +1 to −1 after 25 inputs | With low λ the rating drops faster and settles at a less extreme value. |

**There is no adversarial evaluation in the original paper.** It does not test liars, colluders, Sybils, delays, or failures.

### C.5 Worked numerical example

*Illustrative scenario (ours, not from the paper). Every number was computed in Python and checked.* Worker agent **W** executes tasks. Agent **A** observes W directly. Agent **B** also reports on W.

**Step 1. Direct experience.** A observed 8 successful and 2 failed tasks by W, so $r^A_W = 8$ and $s^A_W = 2$.

- $E = (8+1)/(8+2+2) = 9/12 = \mathbf{0.75}$ (Eq. 5)
- $\mathrm{Rep} = (8-2)/12 = \mathbf{0.50}$ (Eq. 6)
- Opinion (Eq. 9): $b = 0.667$, $d = 0.167$, $u = 0.167$

*Uncertainty matters.* With 80 successes and 20 failures (the same 80% success ratio), $E = 0.794$ and $u = 0.020$. The point estimate barely changes, but certainty is far higher. BRS's headline score (Eq. 5 or 6) hides this difference. You have to look at *u*, or at the variance of the distribution, to see it.

**Step 2. Combining (Eq. 7), without discounting.** B reports $r^B_W = 1$ and $s^B_W = 3$.

- Combined: $r = 9$, $s = 5$, so $E = 10/16 = \mathbf{0.625}$ and $\mathrm{Rep} = 4/16 = \mathbf{0.25}$.
- B's four observations pulled W's score down sharply.

**Step 3. Discounting (Eq. 10).** A only partly trusts B as a source, with $r^A_B = 4$ and $s^A_B = 1$.

- Denominator: $(s^A_B + 2)(r^B_W + s^B_W + 2) + 2r^A_B = 3 \cdot 6 + 8 = 26$
- $r^{A:B}_W = 2\cdot4\cdot1/26 = 4/13 \approx 0.308$
- $s^{A:B}_W = 2\cdot4\cdot3/26 = 12/13 \approx 0.923$
- B's evidence now counts as about 1.23 observations instead of 4.
- Combining with A's own evidence: $r = 8.308$, $s = 2.923$, so $E = \mathbf{0.703}$ and $\mathrm{Rep} = \mathbf{0.407}$.
- *Cross-check:* going through opinions (Eqs. 8 and 9) and converting back with $r = 2b/u$ and $s = 2d/u$ gives the same 0.308 and 0.923.

**Step 4. Forgetting (Eqs. 12–14). Order matters.** Take the same 10 outcomes in two orders:

| λ | 8 good, then 2 bad (W recently degraded) | 2 bad, then 8 good (W recovered) |
|---|---|---|
| 1.0 | r=8.00, s=2.00 → E=0.750 | r=8.00, s=2.00 → E=0.750 |
| 0.9 | r=4.61, s=1.90 → E=0.659 | r=5.70, s=0.82 → E=0.787 |
| 0.5 | r=0.50, s=1.50 → E=0.375 | r=1.99, s=0.01 → E=0.748 |

With λ < 1, BRS reacts to *recent* behaviour, which is the point of forgetting. The cost is a capped maximum score:

| λ | 1.0 | 0.9 | 0.7 | 0.5 | 0.0 |
|---|---|---|---|---|---|
| Maximum Rep (Eq. 19 limit) | 1 | 0.833 | 0.625 | 0.500 | 0.333 |

**Step 5. Graded feedback (Eq. 15).** A task finishes correctly but late, so the observer gives $v = 0.5$ with $w = 1$. That becomes $r = 0.75$ and $s = 0.25$. Graded feedback lets "partly good" outcomes be expressed.

**Step 6. Why this matters for staleness [INF].** Suppose two workers each produce 70 "good" and 30 "bad" outcomes:

- **W₁** is honest, but 30% of its capacity reports were out of date by the time they were used.
- **W₂** deliberately misreports 30% of the time.

If each "bad" outcome is recorded as one unit of negative feedback, BRS gives both workers exactly the same state: $r = 70$, $s = 30$, $E = 71/102 \approx 0.696$.

The published model has no explicit input for *why* an outcome was bad. The only route is for whoever produces the feedback to encode it in *v* or *w* (Eq. 15), and the paper gives no guidance on doing so. See section H.

*Caveat:* this is a constructed illustration of a modelling limitation. It is not an empirical result.

---

## D. Assumptions

| Assumption | Status | Relevance to cloud allocation |
|---|---|---|
| Interaction outcomes can be reduced to positive and negative evidence | [SRC] (core of the model) | Reasonable for "task completed correctly by deadline" (yes/no). It is lossy for continuous quantities such as reported CPU vs actual CPU. |
| All agents are **authenticated** and **cannot change identity** | [SRC] stated explicitly (Sec. 2.7, Fig. 2, Conclusion) | Achievable in a closed cluster with signed container identities. Not achievable in open systems. |
| Feedback sources are **independent**, so the same evidence is never counted twice | [SRC] (Secs. 2.4, 2.5) | Easily violated with gossip. If B forwards C's opinion and A also hears C directly, C is double-counted. |
| A **central collection centre** *C* receives, discounts, and stores all feedback | [SRC] (Sec. 2.7, Fig. 2) | Conflicts with a decentralised architecture unless the centre is replaced (see H). |
| Feedback is reasonably honest, with discounting as the only defence | [SRC] (no filtering in the original) | Unsafe if malicious workers can submit feedback. |
| Behaviour is stationary, unless λ < 1 | [SRC] / [INF] | Cloud workers change over time through load, degradation, and updates, so λ < 1 is needed. |
| Feedback arrives in the order it was generated | [INF] from Eq. 12 ("order matters") | Violated by network delay and reordering. See G. |
| Time does not appear in the model, only the sequence index *i* | [INF] | Feedback age is never represented, so a stale outcome counts the same as a fresh one. |

---

## E. Strengths

- **Statistical foundation [SRC].** The estimate is the Bayesian posterior mean of a Bernoulli parameter under a uniform prior (Laplace's rule of succession). It is not an ad hoc formula, so its behaviour is easy to justify in a report.
  - *Qualification [INF]:* this strict Bayesian reading holds for the **core** (Eqs. 1–7) only when the counted outcomes are independent observations of the same *p*.
  - Discounting (Eq. 10) comes from Jøsang's subjective logic rather than Bayesian conditioning.
  - Fractional, weighted (Eq. 15) and decayed (Eq. 12) evidence are reasonable heuristics, but they are no longer plain counts of observations.
  - We should say "statistically motivated" rather than "statistically optimal".
- **Uncertainty is built in [SRC].** Through the opinion mapping (Eq. 9), $u = 2/(r+s+2)$ shrinks as evidence accumulates. A newcomer and a well-known agent with the same mean are distinguishable.
- **Cheap computation [INF].** State is two numbers per (observer, target) pair. Each update, combination, or discounting step is O(1). The recursive form of forgetting (Eq. 13) needs no history.
- **Composable [SRC].** The ⊕ operator is commutative and associative, so evidence from many sources can be merged in any order. This is very useful for replication in a distributed system (see H).
- **Flexible building blocks [SRC].** Discounting, forgetting, and weighting are optional modules. The paper presents BRS explicitly as building blocks.
- **Widely used as a foundation.**
  - TRAVOS uses the same Beta representation and explicitly compares itself with BRS (Teacy et al. 2006) [SRC-checked].
  - Whitby et al. (2004) extend BRS with rating filtering [SRC-partial].
  - Ganeriwal et al. (2008) build a sensor-network framework in which nodes maintain reputation for other nodes, using a Beta reputation formulation. This suggests the engine can be used without a single centre. *Abstract-level evidence only; full text not yet read* [SRC-partial].
  - In grid scheduling, Sonnek et al. (2007) rate workers with $(n+1)/(N+2)$, where *n* is correct results and *N* is tasks attempted [SRC-checked]. This is algebraically identical to BRS Eq. 5, though they don't present it as BRS. Their setting is a **centralised push** scheduler, not a pull queue.

---

## F. Limitations

| Limitation | Evidence |
|---|---|
| **Binary model.** Graded feedback via Eq. 15 is a workaround. Jøsang and Haller (2007) themselves describe it as mathematically awkward, which motivated the Dirichlet (multinomial) generalisation. | [SRC-partial] |
| **No defence against unfair ratings beyond discounting.** A malicious source with good standing, or many colluding sources, can push scores. Whitby et al. (2004) later added iterative filtering. It rejects an advisor whose ratings place the majority-derived reputation in the q or 1−q quantile tail of that advisor's own Beta distribution (described in secondary sources; the original is not openly accessible). Zhang (2011) states that this filtering is effective only when a *significant majority* of ratings are fair. | [SRC] / [SRC-partial] |
| **Little data (cold start).** Every unknown agent starts at E = 0.5 (Rep = 0). A few early outcomes swing the estimate heavily (e.g. one failure gives E = 0.33). | [SRC] prior; [INF] sensitivity |
| **Changing behaviour.** λ < 1 helps, but λ is a fixed global constant with no guidance on choosing it, and it caps the maximum reputation (Eq. 19). A low λ tracks change but is noisy and compresses the difference between good and excellent agents. | [SRC] cap and lack of guidance; [INF] noise and compression |
| **Strategic cheating.** Kerr and Cohen (2009) attacked five trust and reputation models, **including BRS** (Jøsang and Ismail 2002), in a simulated marketplace. The attacks were proliferation (many accounts), reputation lag, re-entry, and value imbalance (honest on small sales, cheating on large ones). They conclude that every tested system was vulnerable to at least one attack that made cheating more profitable than honesty. **Caveats:** in their tests BRS reviews were *not* discounted, because all reviewers were honest. Their claims are existential: a successful attack shows a vulnerability exists, but a failed one doesn't prove robustness. I have deliberately not copied their per-model figures. Check their results table directly before quoting numbers. | [SRC-checked] |
| **Identity and Sybil attacks.** These are outside scope by assumption. Whitewashing is attractive whenever E < 0.5, because re-joining resets the agent to 0.5. | [SRC] assumption; [INF] consequence |
| **Communication cost.** Not analysed in the paper. In a centralised design, each interaction produces one feedback message to *C*. In a decentralised design, cost depends on how (r, s) pairs are gossiped. | [INF] |
| **No notion of context.** One score per agent, with no distinction between task types or resource dimensions. | [INF] |

---

## G. Fault handling

What the original paper demonstrates, versus what remains unknown:

| Fault | Original BRS (Jøsang and Ismail 2002) | Later literature | Our assessment |
|---|---|---|---|
| Dishonest or malicious **workers** (bad task execution) | Handled in principle: negative outcomes increase *s*. No adversarial experiment. | Ganeriwal et al. (2008) apply a Beta reputation formulation to misbehaving and faulty sensor nodes [SRC-partial, abstract only] | Works if outcomes are observable and attributable. Needs experimental validation. |
| Dishonest **feedback providers** (lying about others) | Discounting only (Eq. 10). No filtering. | Whitby et al. (2004) filtering [SRC-partial]. TRAVOS (Teacy et al. 2006) compared itself with **BRS plus Whitby filtering** in a reputation-only setting with 20 sources [SRC-checked]. With lying sources, TRAVOS's mean estimation error was less than or equal to BRS's. With noisy sources TRAVOS usually did better, with one exception. | Original BRS is weak here. Even the filtered version relies on a fair majority. |
| **Incorrect resource reports** | Not addressed | – | BRS can only penalise them if the mismatch is turned into negative feedback. It cannot judge whether the mismatch was deliberate. |
| **Stale or delayed information** | **Not addressed.** The model has no timestamps, and the forgetting order depends on arrival order. | The reputation lag attack: a seller is honest, then cheats during the delay before negative ratings take effect, then abandons the account. Kerr and Cohen (2009) demonstrated it against BRS among others [SRC-checked]. Sirur and Muller (2019) give a formal model [SRC-partial]. | **The key gap for us.** Two separate problems: (1) stale *reports* cause honest workers to be penalised; (2) stale *reputation* lets dishonest workers keep trust. |
| **Network faults** | Not addressed | – | A timeout is indistinguishable from a failed task unless the observer treats it differently. This risks false distrust. |
| **Agent failures (crash)** | Not addressed | – | A crash shows up as failed tasks, so *s* increases. That may be appropriate for reliability but wrong for "honesty". |
| **Missing feedback** | Weight 0 is the same as no feedback [SRC] | – | Score stays unchanged and uncertainty *u* stays high. This is a reasonable default. |
| **Cold start / newcomers** | Uniform prior r = s = 0, so E = 0.5 [SRC] | – | Neutral start. Vulnerable to whitewashing (see F). |
| **Behaviour changing over time** | Forgetting factor λ (Eqs. 12–14, Examples D and E) [SRC] | Value-imbalance and reputation-lag attacks exploit behaviour that changes over time (Kerr and Cohen 2009) [SRC-checked]. TRAVOS explicitly assumes behaviour does not change over time (Teacy et al. 2006) [SRC-checked]. | Partially handled. The choice of λ is open. |

---

## H. Brief suitability for a decentralised pull-based queue

> **Scope note.** Ken and I own Task #4 (existing algorithms and fault analysis). The architecture questions belong to Task #5 (Rida and NicHarney). This section only asks what BRS's documented properties imply for a pull-based queue. It does not design that queue. Everything here is **[INF]** or **[PROP]**.

### H.1 Is a pull-based worker's capacity information fresh? (corrected)

*v0.1 of this page said a worker's claim was "fresh by construction". That was too strong.*

In a pull model, the worker's request expresses its **own estimate of spare capacity when it asks**. That is usually closer to the moment of use than a periodic report read by a remote scheduler. It is **not necessarily fresh, accurate, or still valid** when the task runs [INF]:

- **It is self-reported.** A dishonest or misconfigured worker can still over-claim and pull more than it can handle. Pulling does not remove the honesty question.
- **There is a request-to-execution gap** (queue round-trip, lease grant, input download). Local load can change during it, for example from co-located containers or background jobs.
- **Prefetching or batch pulling** commits future capacity based on present state.
- **Demand is unknown at pull time.** The worker usually doesn't know a task's resource demand before it pulls, so "I have capacity" is relative to an unknown requirement.
- **Shared state can still be stale.** Any agent that reads *other* workers' state from the shared context is exposed to the same staleness as a push system.

**Conclusion.** Pull removes *one* source of staleness: a scheduler acting on an old report. It does not remove staleness generally. How much it reduces trust-relevant staleness is an **open empirical question for Task #5**. I have not found literature that measures it. That is a search result, not evidence of a research gap.

### H.2 What BRS's documented properties imply

| BRS property [SRC] | Implication for a decentralised pull queue [INF] |
|---|---|
| Two counters (r, s) per target; O(1) update | Cheap enough for every agent to keep locally |
| ⊕ is commutative and associative (Eq. 7) | Evidence from many agents could be merged in any order, so it suits replication without a coordinator |
| Forgetting depends on arrival order (Eq. 12) | Under network reordering, replicas could reach different scores from the same evidence |
| Independence assumption (Secs. 2.4–2.5) | Gossip that forwards opinions risks double-counting |
| Original architecture uses a central centre *C* (Fig. 2) | A direct implementation, e.g. trust stored in one queue service, recreates a central component |
| No representation of time or information age | BRS cannot, as published, separate "late or stale" from "wrong or dishonest" |
| Graded feedback with weight *w* (Eq. 15) | The one existing mechanism through which context (e.g. information age) *could* be fed in |

### H.3 Possible directions (for discussion with Task #5; not developed here) [PROP]

1. **Separate counters per behaviour.** For example, one for execution reliability (task correct and on time) and one for pull honesty (pulled task started within its lease), rather than one combined score.
2. **Time-based decay.** Use $r=\sum_i r_i\,\lambda^{(t_{now}-t_i)/\Delta}$ instead of sequence-based λ. This makes forgetting independent of arrival order. *Prior art not yet searched.*
3. **Staleness-aware weighting** through Eq. 15. Lower *w*, or adjust *v*, for discrepancies explained by information age or known recent placements. This links to our 6 Nov scoping idea.
4. **Use uncertainty in eligibility.** Base eligibility on a lower quantile of the Beta distribution rather than its mean, so newcomers are limited until evidence accumulates.

---

## I. Evaluation ideas (fault-analysis focus)

> No results yet. These are proposed experiments.

**Faults to inject**

- Workers that always or sometimes return bad results.
- Oscillating workers (good, then bad).
- Re-entry and whitewashing.
- Lying feedback providers, alone or colluding.
- Report or feedback delay and reordering.
- Crash and churn.

**Metrics**

- False-positive distrust rate (honest workers wrongly penalised).
- Detection rate and time to detect.
- Task completion and deadline success.
- Messages per task.

**Baselines**

- No trust.
- BRS with λ = 1.
- BRS with λ < 1.
- BRS with Whitby-style filtering.
- Ken's EigenTrust and PeerTrust.
- FIRE.

**Key fault-analysis experiment.** Hold the dishonest fraction fixed, increase delay, and measure how honest workers' false-distrust rate changes under each algorithm.

---

## J. Final assessment

**Suitability: a good *foundation* for trust estimation, insufficient *as published* for our fault model.**

| | |
|---|---|
| ✅ Established strengths [SRC] | Beta posterior as the trust estimate; explicit uncertainty; O(1) updates; commutative combination; Eq. 15 weighting |
| ⚠️ Documented weaknesses [SRC / SRC-checked] | Assumes a central centre *C*, authenticated identities, and independent feedback; only discounting against unfair ratings; vulnerable to strategic cheating, including reputation lag (Kerr and Cohen 2009) |
| ❌ Not addressed at all | Information age or staleness; network faults compared with misbehaviour; crashes compared with dishonesty |
| 💡 Possible adaptations [PROP] | See H.3. These are ideas only, and they overlap with Task #5 |

### Open research questions (fault-analysis focus)

1. Can BRS, as published, separate an honest-but-stale worker from a dishonest one? Our analysis (C.5 Step 6) says no. Is there published work that adds information age to Beta reputation? (Not yet searched systematically.)
2. How fast do honest workers lose trust under increasing delay, with λ = 1 compared with λ < 1? This needs an experiment.
3. How does BRS compare with EigenTrust, PeerTrust and FIRE under the same injected faults? Agree a common fault set with Ken.
4. For Task #5 rather than us: how much trust-relevant staleness remains in a pull-based queue (H.1)?

### Evidence still missing

- [ ] Whitby et al. (2004/2005): full text not openly accessible. Request it via the Leeds library, or rely on the secondary descriptions and say so.
- [ ] Ganeriwal et al. (2008): read the full text to confirm how nodes update and integrate Beta reputation.
- [ ] Sirur and Muller (2019): read the formal model of the reputation lag attack.
- [ ] Align the comparison table format with Ken's EigenTrust and PeerTrust pages.

---

## Comparison hooks for Ken (EigenTrust / PeerTrust)

Suggested shared table. The BRS and FIRE columns are checked against the original papers; Ken fills his columns.

| Property | BRS | EigenTrust | PeerTrust | FIRE |
|---|---|---|---|---|
| Trust representation | Beta posterior (r, s), E in [0, 1] | | | Recency-weighted mean of ratings in [−1, 1], plus reliability ρ in [0, 1] |
| Global or local trust | Local per observer, or central at *C* | | | Local, per evaluator |
| Handles uncertainty explicitly | Yes (u, variance) | | | Yes: reliability from evidence quantity and consistency |
| Handles changing behaviour | Sequence-based λ forgetting | | | Time-based recency weighting; history limited to H ratings |
| Defence against false feedback | Discounting only (filtering added later by Whitby et al.) | | | None in the 2006 paper (honesty assumed); credibility model in Huynh's thesis |
| Requires central component | Original: yes (*C*) | | | No (decentralised); uses a referral network |
| Cost per evaluation | O(1) update | | | O(H) per component, plus referral messages for WR |
| Handles stale information | No | | | Down-weights *old ratings*, not ratings made from *stale information* |

---

## References

**Read in full**

1. Jøsang, A. and Ismail, R. 2002. The Beta Reputation System. In: *Proceedings of the 15th Bled Electronic Commerce Conference: e-Reality: Constructing the e-Economy, 17–19 June 2002, Bled, Slovenia*. Available from: https://aisel.aisnet.org/bled2002/41

**Full text accessed; specific claims checked [SRC-checked]**

2. Teacy, W.T.L., Patel, J., Jennings, N.R. and Luck, M. 2006. TRAVOS: Trust and reputation in the context of inaccurate information sources. *Autonomous Agents and Multi-Agent Systems*. **12**(2), pp.183–198. https://doi.org/10.1007/s10458-006-5952-x
3. Kerr, R. and Cohen, R. 2009. Smart cheaters do prosper: defeating trust and reputation systems. In: *Proceedings of the 8th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2009), Budapest*. pp.993–1000.
4. Sonnek, J., Chandra, A. and Weissman, J.B. 2007. Adaptive reputation-based scheduling on unreliable distributed infrastructures. *IEEE Transactions on Parallel and Distributed Systems*. **18**(11), pp.1551–1564. https://doi.org/10.1109/TPDS.2007.1094

**Abstract, metadata or secondary description only [SRC-partial]**

5. Whitby, A., Jøsang, A. and Indulska, J. 2004. Filtering out unfair ratings in Bayesian reputation systems. In: *Proceedings of the 7th International Workshop on Trust in Agent Societies (at AAMAS 2004), New York*. (A journal version is cited by Jøsang as *The Icfai Journal of Management Research*, 4(2), pp.48–64, 2005.)
6. Ganeriwal, S., Balzano, L.K. and Srivastava, M.B. 2008. Reputation-based framework for high integrity sensor networks. *ACM Transactions on Sensor Networks*. **4**(3), article 15. https://doi.org/10.1145/1362542.1362546
7. Sirur, S. and Muller, T. 2019. The reputation lag attack. In: *Trust Management XIII (IFIPTM 2019)*. Springer. https://doi.org/10.1007/978-3-030-33716-2_4
8. Zhang, J. 2011. Extensive experimental validation of a personalized approach for coping with unfair ratings in reputation systems. *Journal of Theoretical and Applied Electronic Commerce Research*. **6**(3). https://doi.org/10.4067/S0718-18762011000300005
9. Jøsang, A. and Haller, J. 2007. Dirichlet reputation systems. In: *Proceedings of the 2nd International Conference on Availability, Reliability and Security (ARES 2007)*. (DOI to be verified.) Author copy: https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jh2007-ares.pdf

---

### Change log

- **v0.3 (18 Nov 2026)**
  - Final self-review.
  - The summary now says "statistically motivated", to match the qualification in E.
  - Replaced the unverified "RFSN" label with the citation of Ganeriwal et al. (2008).
  - Separated source claims from inferences in the λ limitation.
  - Added wiki links.
- **v0.2 (18 Nov 2026)**
  - Scoped the page to Task #4.
  - Corrected the "pull-based capacity is fresh by construction" claim (H.1).
  - Condensed the architecture proposals into H.3.
  - Independently re-verified Eqs. 16–21 against the basic definitions.
  - Checked TRAVOS, Kerr and Cohen, and Sonnek et al. against their full texts. Kerr and Cohen *did* test BRS. Sonnek et al. use a push scheduler, not pull.
  - Qualified the "statistical foundation" claim.
  - Separated reference reading status into three levels.
- **v0.1 (18 Nov 2026)** — first draft.
