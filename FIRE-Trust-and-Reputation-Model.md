# FIRE Trust and Reputation Model

> **Issue:** #4 — Investigate Existing Trust Algorithms and Fault Analysis
> **Researcher:** Nicolas (NicolasIssa1)
> **Status:** DRAFT v0.2 (18 Nov 2026). Self-reviewed by Nicolas; awaiting review by Ken. Not reviewed by the supervisor.
> **Scope:** Task #4 only. Section H briefly discusses pull-queue relevance as part of the structure agreed with Ken.
> **Related pages:** [[Beta Reputation System|Beta-Reputation-System]] · [[FIRE vs Beta Reputation System comparison|FIRE-vs-Beta-Reputation-System-Comparison]] · [[Investigate Existing Trust Algorithms and Fault Analysis|Investigate-Existing-Trust-Algorithms-and-Fault-Analysis]] · EigenTrust and PeerTrust pages (Ken, to follow)

**Evidence labels** (same as the BRS page)

| Label | Meaning |
|---|---|
| **[SRC]** | Stated or shown in the original FIRE paper (read; equations and tables checked visually against the PDF) |
| **[SRC-checked]** | Full text accessed and the specific claim checked |
| **[SRC-partial]** | Abstract or secondary description only |
| **[INF]** | My reasoning, not stated by the authors |
| **[PROP]** | Our proposed adaptation, not part of FIRE |

---

## Summary (one paragraph)

FIRE is a **decentralised** trust model for open multi-agent systems, where agents join and leave freely and no central authority exists. Every agent stores ratings in [−1, +1] and combines **four sources of trust information**:

- **Interaction trust (IT):** its own direct experience.
- **Role-based trust (RT):** hand-written rules about roles and relationships.
- **Witness reputation (WR):** ratings from other agents, found through a referral network.
- **Certified reputation (CR):** references that the *target agent itself* collects from past partners and shows on request.

Each source produces a value using a **recency-weighted mean**, together with a **reliability** score. The four are then merged into one trust value with its own reliability.

In the authors' simulated marketplace, FIRE beat a no-trust baseline and the centralised SPORAS model, and it coped with several kinds of change. However, the paper **explicitly assumes that all agents report honestly** (Assumption 2). It does not handle lying witnesses or inflated references, and it states this as its main limitation.

---

## A. Original academic source

| Field | Detail |
|---|---|
| Title | *An integrated trust and reputation model for open multi-agent systems* |
| Authors | Trung Dong Huynh, Nicholas R. Jennings, Nigel R. Shadbolt (University of Southampton) |
| Year | 2006 (published online 10 March 2006) |
| Venue | *Autonomous Agents and Multi-Agent Systems*, **13**(2), pp.119–154 |
| DOI | https://doi.org/10.1007/s10458-005-6825-4 |
| Repository record | https://eprints.soton.ac.uk/262593 |
| Copy read | A full-text PDF hosted on a third-party university course page (36 pages). Equations 1–7, Table 4, Assumptions 1–2 and Section 6 were checked visually. **For the report, cite the DOI and access the paper through the Leeds library**, not this copy. |

**Suggested citation (Leeds Harvard):**
Huynh, T.D., Jennings, N.R. and Shadbolt, N.R. 2006. An integrated trust and reputation model for open multi-agent systems. *Autonomous Agents and Multi-Agent Systems*. **13**(2), pp.119–154. Available from: https://doi.org/10.1007/s10458-005-6825-4

**Earlier versions (cite the 2006 journal paper as the definitive source):**
- Huynh, Jennings and Shadbolt (2004) at ECAI 2004 (pp.18–22).
- The same authors (2004) at the 7th International Workshop on Trust in Agent Societies.

**Follow-up:** Huynh's PhD thesis (2006) adds a reporter-credibility model for inaccurate witness and referee reports [SRC-partial, abstract only].

---

## B. Background and motivation [SRC]

- **Problem.** In *open* multi-agent systems, agents are owned by different stakeholders, join and leave at any time, and no central authority controls them. Agents need to choose good interaction partners despite this uncertainty.
- **Environment.** Open MAS in general. The paper names the Grid, the Semantic Web, pervasive computing and peer-to-peer systems as examples. The evaluation uses a simulated service marketplace of providers and consumers.
- **Why it was proposed.** The authors argue that existing models each rely on only some sources of trust information. A model relying only on direct experience or only on witnesses may often have *no* information at all, especially for newcomers. FIRE integrates four sources so it can give a trust estimate "in most circumstances".
- **Key new idea: Certified Reputation.** The target agent itself stores references from past partners and presents them on request. The evaluator therefore doesn't need to search the network for witnesses.
- **Assumptions that motivated the method** (stated explicitly):
  - **Assumption 1:** agents are willing to share their experiences with others, as witnesses or referees.
  - **Assumption 2:** agents are honest in exchanging information with one another.

  The authors acknowledge that Assumption 2 is unrealistic for open MAS. They adopt it to test whether the integrated approach works first.

---

## C. How the algorithm works

### C.1 Intuition first

Imagine choosing a contractor. You consider:

1. **IT:** how they did on your own past jobs, with recent jobs counting more.
2. **RT:** general rules you hold, such as "government-certified contractors are usually reliable".
3. **WR:** what friends, and friends-of-friends, say about them.
4. **CR:** references the contractor hands you, which they chose.

For each source you form an opinion and ask how much to rely on it. More evidence, and more consistent evidence, means more reliance. You then combine the four opinions, giving more weight to sources that are both inherently trustworthy and reliable this time.

### C.2 Ratings [SRC]

A rating is a tuple

$$
r = (a, b, c, i, v)
$$

| Field | Meaning |
|---|---|
| $a$ | Evaluator (the agent giving the rating) |
| $b$ | Target (the agent being rated) |
| $c$ | **Term**, i.e. the aspect being rated (e.g. quality, honesty, timeliness) |
| $i$ | The interaction the rating refers to |
| $v$ | Rating value in $[-1, +1]$: −1 absolutely negative, 0 neutral, +1 absolutely positive |

Each agent keeps at most the **H latest ratings** it has given to each other agent (the *rating history size*).

### C.3 Equations (numbered as in the original paper) [SRC]

**Eq. 1. Trust value of one component *K***. This is a weighted mean of the relevant ratings:

$$
\mathcal{T}_K(a,b,c) = \frac{\sum_{r_i \in \mathcal{R}_K(a,b,c)} \omega_K(r_i)\cdot v_i}{\sum_{r_i \in \mathcal{R}_K(a,b,c)} \omega_K(r_i)}
$$

Here $K \in \{I, R, W, C\}$, $\mathcal{R}_K(a,b,c)$ is the set of ratings collected by component *K*, and $\omega_K(r_i) \ge 0$ is the **rating weight function**.

**Eq. 2. Rating reliability**. More (weighted) evidence means more reliability:

$$
\rho_{RK}(a,b,c) = 1 - e^{-\gamma_K \sum_{r_i \in \mathcal{R}_K(a,b,c)} \omega_K(r_i)}
$$

**Eq. 3. Deviation reliability**. More agreement among ratings means more reliability:

$$
\rho_{DK}(a,b,c) = 1 - \frac{1}{2}\cdot\frac{\sum_{r_i} \omega_K(r_i)\cdot\lvert v_i - \mathcal{T}_K(a,b,c)\rvert}{\sum_{r_i} \omega_K(r_i)}
$$

**Eq. 4. Component reliability**

$$
\rho_K(a,b,c) = \rho_{RK}(a,b,c)\cdot\rho_{DK}(a,b,c)
$$

**Eq. 5. Recency weight** (used for IT; the paper also uses it for WR and CR):

$$
\omega_I(r_i) = e^{-\frac{\Delta t(r_i)}{\lambda}}
$$

Here $\Delta t(r_i)$ is the time between now and when the rating was recorded, and λ is the **recency scaling factor**. The paper's example sets $\lambda = -\dfrac{5}{\ln(0.5)}$, so a rating 5 time units old has half the weight of a new one.

**Role-based trust** applies Eq. 1 to rules of the form $rul = (role_a, role_b, c, e, v)$. Here $e \in [0,1]$ is the rule's influence (belief strength), and the weight is $\omega_R(r_i) = e_i$.

**Eq. 6. Composite trust value**

$$
\mathcal{T}(a,b,c) = \frac{\sum_{K\in\{I,R,W,C\}} w_K\cdot\mathcal{T}_K(a,b,c)}{\sum_{K\in\{I,R,W,C\}} w_K}, \qquad w_K = W_K\cdot\rho_K(a,b,c)
$$

**Eq. 7. Composite reliability**

$$
\rho_{\mathcal{T}}(a,b,c) = \frac{\sum_{K} w_K}{\sum_{K} W_K}
$$

(Eq. 8 in the paper is the Boltzmann exploration rule used by the *testbed* consumers to pick providers. It is not part of the trust model itself. It was identified from the text extraction and not transcribed here.)

### C.4 Witness and certified reputation processes [SRC]

**Witness reputation (WR)** works through a referral process (a variant of Yu and Singh's referral system):

1. Agent *a* asks up to **n_BF** acquaintances (the *branching factor*) for ratings of *b* on term *c*.
2. Acquaintances that have rated *b* return their ratings.
3. Those that haven't return referrals to n_BF of *their* acquaintances who are likely to know *b*.
4. This continues until enough witnesses are found or the chain reaches length **n_RL** (the *referral length threshold*).

In this paper, the WR weight is recency only ($\omega_W = \omega_I$). It does **not** include witness credibility, "since we currently assume all agents are honest". A credibility model is left for future work.

**Certified reputation (CR):**

- After each transaction, *b* asks its partner for a rating and stores selected ratings locally.
- When *a* is interested, *b* presents its references, and *a* computes CR using Eq. 1.
- The paper notes that a rational agent will present only its best ratings, so CR "probably overestimates" expected behaviour.
- Collusion between a target and its referees is possible.
- Digital signatures are suggested to prevent tampering, but not implemented.
- The weight is again recency only ($\omega_C = \omega_I$).

### C.5 Default parameters (Table 4 of the paper) [SRC]

| Parameter | Symbol | Value |
|---|---|---|
| Local rating history size | H | 10 |
| IT recency scaling factor | λ | −5/ln(0.5) ≈ 7.21 (5-round half-life) |
| Branching factor | n_BF | 2 |
| Referral length threshold | n_RL | 5 |
| Component coefficients | W_I, W_R, W_W, W_C | 2.0, 2.0, 1.0, 0.5 |
| Reliability slope (all components) | γ_I, γ_R, γ_W, γ_C | −ln(0.5) ≈ 0.693 |

With γ = −ln(0.5), Eq. 2 becomes $\rho_{RK} = 1 - 0.5^{\sum\omega}$. A total rating weight of 1 gives reliability 0.5, a weight of 2 gives 0.75, and a weight of 3 gives 0.875 [INF; arithmetic].

The coefficients W_K express how much each source is trusted by default. Direct experience (IT) and owner rules (RT) count most, witnesses less, and self-presented references (CR) least, because they are expected to exaggerate.

### C.6 Variable glossary

| Symbol | Meaning |
|---|---|
| $a, b$ | Evaluator and target agents |
| $c$ | Term (the aspect of behaviour being rated) |
| $v_i$ | Value of rating $r_i$, in [−1, +1] |
| $K$ | Component: I (interaction), R (role-based), W (witness), C (certified) |
| $\mathcal{R}_K(a,b,c)$ | Ratings (or rules) used by component *K* |
| $\omega_K(r_i)$ | Weight of a rating in component *K* |
| $\mathcal{T}_K$ | Trust value of component *K*, in [−1, +1] |
| $\rho_{RK}, \rho_{DK}, \rho_K$ | Rating reliability, deviation reliability, and their product, each in [0, 1] |
| $\gamma_K$ | Slope of the rating-reliability curve |
| $\Delta t(r_i)$ | Age of the rating |
| $\lambda$ | Recency scaling factor |
| $e$ | Influence or belief strength of a role-based rule |
| $W_K$ | Default coefficient of component *K* |
| $w_K$ | Effective weight $W_K \rho_K$ |
| $\mathcal{T}, \rho_{\mathcal{T}}$ | Composite trust and its reliability |
| H, n_BF, n_RL | History size, branching factor, referral length threshold |

### C.7 Worked numerical example

*Illustrative scenario (ours). It uses the paper's Table 4 parameters. Every number was computed in Python.* Agent *a* evaluates worker *b* on term *c* = "task execution". Each rating is written as (age in rounds, value).

**IT** (a's own ratings): (0, 0.8), (2, 0.6), (5, −0.4), (10, 1.0)

- Recency weights (Eq. 5): 1.000, 0.758, 0.500, 0.250. Their sum is 2.508.
- $\mathcal{T}_I = 0.520$ (Eq. 1)
- $\rho_{RI} = 1 - 0.5^{2.508} = 0.824$ (Eq. 2)
- $\rho_{DI} = 0.817$ (Eq. 3)
- $\rho_I = 0.673$ (Eq. 4)

**RT:** there are no applicable rules, so the component's weight sum is 0. That gives $\rho_{RR} = 0$, hence $w_R = 0$. The RT component drops out of Eq. 6 but still counts in the denominator of Eq. 7 [INF from Eqs. 2, 6, 7].

**WR** (witness ratings): (1, 0.2), (3, 0.4), (8, −0.6)

- Weights: 0.871, 0.660, 0.330
- $\mathcal{T}_W = 0.129$ and $\rho_W = 0.631$

**CR** (references presented by *b*): (2, 1.0), (4, 0.9)

- $\mathcal{T}_C = 0.957$ and $\rho_C = 0.588$
- *b* chose these references, so the high value is expected (see C.4).

**Composite** (Eq. 6), with effective weights $w_I = 2.0 \times 0.673 = 1.346$, $w_W = 0.631$, $w_C = 0.5 \times 0.588 = 0.294$:

$$
\mathcal{T} = \frac{1.346(0.520) + 0.631(0.129) + 0.294(0.957)}{1.346 + 0.631 + 0.294} = \mathbf{0.468}, \qquad
\rho_{\mathcal{T}} = \frac{2.271}{5.5} = \mathbf{0.413}
$$

Low reliability flags that the estimate rests on limited and conflicting evidence. The missing RT component also lowers it.

**Why this matters for staleness [INF].** Suppose *a* now records **one new rating of −1**. This could be because *b* missed a deadline after *a* acted on out-of-date load information about *b*. The new rating has age 0, so it gets **full weight**. IT trust drops from **0.520 to 0.087**, and $\rho_I$ drops from 0.673 to 0.566.

FIRE's recency weighting discounts *old ratings*. It does not discount ratings that were produced *from* old information. In fact, the newest, possibly mistaken, judgement has the most influence.

*Caveat:* this is a constructed illustration, not an empirical result.

### C.8 What the paper demonstrates empirically [SRC / SRC-checked]

*How this was checked:*
- **Checked visually against the PDF:** the testbed set-up, Table 3, Table 5, the overall results text, the single-profile text, the remark that CR has low running cost (p.135), and the conclusion.
- **Taken from a machine text extraction and not yet checked against the figures:** the component-comparison results (Figs. 9–11) and the per-experiment dynamic results (Figs. 12–17, Exp. 7). Re-check these before quoting numbers.

**Testbed**

- Providers and consumers sit on a spherical world. Service quality degrades with the distance between consumer and provider.
- Provider profiles: good, ordinary, bad, and intermittent.
- The typical population is 10 good, 40 ordinary, 5 intermittent and 45 bad providers, with 500 consumers per group, over 500 rounds.
- **Metric:** mean utility gain (UG) per consumer group, compared using two-sample t-tests at 95% confidence.
- **Benchmarks:** NoTrust (random selection) and **SPORAS** (a centralised reputation model).

**Findings, as reported**

- **Overall performance.** FIRE outperformed SPORAS by about 2 UG units in the typical population and outperformed NoTrust.
- **Single-profile populations.** FIRE still came out ahead with populations of only good, only ordinary, or only bad providers. With only intermittent providers, all groups were indistinguishable.
- **Each component helps.** WR and CR both improved on IT alone. CR was much cheaper to run than WR.
- **Dynamic environments.** Experiments changed the provider population, the consumer population, provider performance, provider profiles (switching), and provider and consumer locations. FIRE maintained performance in most cases, with a lower level under profile switching. With **all dynamic factors at once**, FIRE stayed roughly in [4.0, 5.0] UG while SPORAS fell to the NoTrust level.

**Not evaluated:**

- Lying witnesses or referees.
- Collusion.
- Sybil or whitewashing attacks.
- Network delay or faults.
- Communication cost in messages or bytes (only rough running-cost remarks).

---

## D. Assumptions

| Assumption | Status | Relevance to cloud allocation |
|---|---|---|
| Agents are **willing** to share ratings as witnesses or referees (Assumption 1) | [SRC] explicit. The authors call witness willingness "not a trivial assumption" | In a cooperative cloud system we can require it. Workers may still fail to respond. |
| Agents are **honest** in exchanging information (Assumption 2) | [SRC] explicit, and acknowledged as unrealistic | **Directly conflicts with our threat model**, in which dishonest workers exist. |
| Agents have identities and remember each other | [INF] needed for ratings $(a, b, \ldots)$ | Achievable with signed container identities. |
| An acquaintance network exists for referrals | [SRC] | Needs an overlay or membership list in a decentralised system. |
| References can be protected against tampering | [SRC] footnote: signatures suggested, not implemented | Feasible with PKI, but signatures don't stop *selection* of the best references. |
| Rules for RT can be written by owners in advance | [SRC] domain-specific and hand-specified | Plausible for operator policies, e.g. node types. |
| Parameters (W_K, γ, λ, H, n_BF, n_RL) are fixed and hand-picked | [SRC] the authors call FIRE "a static parametric model" | Need tuning or sensitivity analysis for our workloads. |
| Ratings are timestamped by *when they were recorded* | [SRC] Eq. 5 | Information age at judgement time is not represented [INF]. |

---

## E. Strengths

- **Designed for decentralised, open systems [SRC].** There is no central server. Each agent computes trust locally. This fits our setting better than the original BRS architecture.
- **Multiple information sources [SRC].** IT, RT, WR and CR mean an estimate is often available even with little direct experience. CR in particular gives fast early learning and low running cost compared with WR [SRC-checked].
- **Explicit reliability [SRC].** Every trust value comes with a reliability measure that combines evidence quantity (Eq. 2) and consistency (Eq. 3). Consistency is something BRS does not measure directly.
- **Time-based recency [SRC].** Weights depend on the *time* since a rating, not its position in a sequence. This is unlike BRS's λ forgetting, and it means the result does not depend on the order ratings arrive in [INF].
- **Context-specific terms [SRC].** Ratings are per term *c*, so different aspects (e.g. execution quality vs honesty of reports) can be tracked separately.
- **Empirical evaluation including dynamism [SRC].** Unlike the BRS paper, FIRE was tested in a simulated multi-agent environment against benchmarks.

---

## F. Limitations

| Limitation | Evidence |
|---|---|
| **Honesty assumption.** WR and CR are vulnerable to false or inaccurate third-party information. The authors state that this assumption is unsuitable for their target domain and list a credibility model as future work. | [SRC] |
| **CR is biased upwards.** Targets present only their best references, and targets and referees can collude. | [SRC] |
| **Cold start for complete newcomers.** FIRE cannot produce a trust value for a new provider with no references or history. The authors suggest RT rules, e.g. membership of a quality-assurance scheme. | [SRC] (footnote 18) |
| **Many hand-tuned parameters.** W_K, γ_K, λ, H, n_BF and n_RL are fixed. The authors propose learning, e.g. lowering W_W and W_C when lying increases. | [SRC] |
| **Communication cost of WR.** Each evaluation may trigger a referral search of up to n_BF branches and n_RL hops. The worst case grows exponentially with n_RL: up to $\sum_{k=1}^{n_{RL}} n_{BF}^{\,k}$ queries, which is 2+4+8+16+32 = 62 at the default settings, if every agent reached returns referrals. | [INF] from the referral process. Not measured in the paper. |
| **Limited history.** Only the latest H ratings per partner are kept. With H = 10, long-term behaviour is forgotten. | [SRC] H; [INF] consequence |
| **Recency is not the same as information freshness.** A new rating based on stale information gets full weight (C.7). | [INF] |
| **Equation 6 mixes components with different biases.** For example, CR's upward bias is only partly offset by the small W_C. | [SRC] bias; [INF] effect |
| **Testbed realism.** A single service type, an honest population, and a spatial model of service quality. Results may not transfer to cloud workloads. | [SRC] setup; [INF] transfer |

---

## G. Fault handling

| Fault | What FIRE (2006) demonstrates | Assessment |
|---|---|---|
| **Badly performing / malicious providers** (bad service) | Handled empirically. Consumers using FIRE avoid bad providers better than NoTrust and SPORAS [SRC] | Supported for poor *service*. Intermittent providers were not distinguishable [SRC] |
| **Lying witnesses or referees** | **Not handled.** Excluded by Assumption 2 [SRC] | Major gap for our threat model. A credibility model appears in Huynh's thesis [SRC-partial] |
| **Inflated or colluding references (CR)** | Acknowledged, not evaluated [SRC] | Partly mitigated by low W_C only |
| **Incorrect resource reports** | Not addressed | Could be modelled as a separate term *c* = "report accuracy" [INF] |
| **Stale or delayed information** | Ratings are down-weighted by their age (Eq. 5) [SRC] | Handles *old ratings*, not ratings made from *old information*. A fresh mistaken rating gets full weight (C.7) [INF] |
| **Network faults** | The referral search may fail to find witnesses because of limited time and resources [SRC] | No explicit fault model. Unanswered referrals simply reduce WR evidence [INF] |
| **Agent failures (crash)** | Not addressed | Failed interactions would produce negative IT ratings. A crashed witness reduces WR evidence [INF] |
| **Missing feedback** | With no ratings, a component has zero reliability and zero weight [INF from Eqs. 2 and 6] | Graceful degradation. Overall reliability ρ_T falls (Eq. 7) |
| **Cold start** | No trust value for complete newcomers. CR and RT partly cover it [SRC] | Better than IT-only models when references exist |
| **Behaviour changing over time** | Recency weighting and history size H. Dynamic experiments show adaptation, including profile switching [SRC] | Supported in the testbed. Strategic oscillation was not tested |

---

## H. Brief suitability for a decentralised pull-based queue

> Scope note: as on the BRS page, this section is brief and is **[INF]/[PROP]**. Architecture design belongs to Task #5.

| FIRE property [SRC] | Implication for a pull-based queue [INF] |
|---|---|
| Fully decentralised; trust computed locally | No central trust server needed. This fits a decentralised design better than the original BRS |
| WR needs referral searches per evaluation | Adds latency and messages *at the moment a pull is decided*. Could be cached or limited |
| CR: the target carries its own references | A worker could attach signed references to its pull request, which suits pull well. But references are self-selected and biased upwards |
| Per-term ratings *c* | Execution reliability, report accuracy and pull honesty can be separate terms |
| Recency weighting by rating age | Supports changing behaviour. Does not separate stale-information errors from dishonesty |
| Honest-reporter assumption | Not acceptable as-is if dishonest workers can also act as witnesses |

**Possible directions (for discussion with Task #5; not developed here) [PROP]:**

1. Use FIRE's per-term structure with a "report accuracy" term whose ratings are discounted by information age.
2. Restrict WR to verifiers, or add a credibility weight (as in Huynh's thesis or TRAVOS), before allowing workers to act as witnesses.
3. Compare FIRE's time-based recency with BRS's sequence-based forgetting under delayed and reordered feedback.

---

## I. Evaluation ideas (fault-analysis focus)

> No results yet. These are proposed experiments.

**Faults to inject.** Use the same fault set as the BRS page, plus **lying witnesses** and **self-selected or inflated references**, which are specific to FIRE.

**Metrics**

- False-positive distrust rate.
- Time to detect dishonest workers.
- Task completion and deadline success.
- **Messages per trust evaluation** (WR referral cost).
- Trust-evaluation latency.

**Baselines**

- No trust.
- FIRE using IT only.
- Full FIRE.
- BRS.
- Ken's EigenTrust and PeerTrust.

**Sensitivity.** Vary λ, H, n_BF, n_RL and W_K, since all are hand-picked in the paper.

---

## J. Final assessment

**Suitability: closer to our decentralised setting than BRS, but its honesty assumption makes it unsafe as-is for a system with dishonest agents.**

| | |
|---|---|
| ✅ Established strengths [SRC] | Decentralised; four information sources; reliability with both quantity and consistency; time-based recency; empirical evaluation including dynamism |
| ⚠️ Documented weaknesses [SRC] | Assumes honest and willing witnesses and referees; CR biased upwards; no trust value for complete newcomers; static hand-tuned parameters |
| ❌ Not addressed | Lying witnesses (in this paper); network faults; communication cost; stale *information* as opposed to old *ratings* |

### Open research questions (fault-analysis focus)

1. How quickly does FIRE degrade when some witnesses lie? The paper does not test this. Huynh's thesis may (to check).
2. In FIRE, does recency weighting make honest workers *more* vulnerable to a single stale-information misjudgement than BRS with λ = 1? C.7 suggests yes. This needs an experiment.
3. What is WR's real message cost at our scale, and is CR alone sufficient?
4. Which parameters matter most (a sensitivity analysis)?

### Evidence still missing

- [ ] Read Huynh's PhD thesis (2006) for the credibility model and any evaluation with lying agents.
- [ ] Check whether later papers attacked FIRE specifically, as Kerr and Cohen did for BRS. (Not yet searched.)

---

## References

**Read (equations, tables, assumptions and conclusion checked visually)**

1. Huynh, T.D., Jennings, N.R. and Shadbolt, N.R. 2006. An integrated trust and reputation model for open multi-agent systems. *Autonomous Agents and Multi-Agent Systems*. **13**(2), pp.119–154. https://doi.org/10.1007/s10458-005-6825-4

**Metadata or abstract only [SRC-partial]**

2. Huynh, T.D., Jennings, N.R. and Shadbolt, N.R. 2004. FIRE: an integrated trust and reputation model for open multi-agent systems. In: *Proceedings of the 16th European Conference on Artificial Intelligence (ECAI 2004), Valencia*. pp.18–22.
3. Huynh, T.D., Jennings, N.R. and Shadbolt, N.R. 2004. Developing an integrated trust and reputation model for open multi-agent systems. In: *Proceedings of the 7th International Workshop on Trust in Agent Societies, New York*.
4. Huynh, T.D. 2006. *Trust and reputation in open multi-agent systems*. PhD thesis, University of Southampton. https://eprints.soton.ac.uk/262759

---

### Change log

- **v0.2 (18 Nov 2026)**
  - Final self-review.
  - Marked which results were checked visually and which came from text extraction.
  - Advised citing the DOI rather than the third-party PDF copy.
  - Added wiki links.
- **v0.1 (18 Nov 2026)** — first draft.
