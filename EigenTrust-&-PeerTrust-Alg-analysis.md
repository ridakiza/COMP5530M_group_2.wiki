## Part A : EigenTrust

EigenTrust gives each peer one global trust value (Sepandar). It was made for P2P file sharing. A peer rates each download as good or bad. The system then combines all ratings into one score per peer, like PageRank.

### A.1 Maths

**Step 1 — Local trust** (Sepandar,)

```math
s_{ij} = \mathrm{sat}(i,j) - \mathrm{unsat}(i,j)
```

**Step 2 — Normalised local trust** (Sepandar)

```math
c_{ij} = \begin{cases} \dfrac{\max(s_{ij},\,0)}{\sum_{m} \max(s_{im},\,0)} & \text{if } \sum_{m} \max(s_{im},\,0) > 0 \\[2ex] p_j & \text{otherwise} \end{cases}
```

**Step 3 — Global trust, by power iteration** (Sepandar)

```math
\vec{t}^{\,(0)} = \vec{p}, \qquad \vec{t}^{\,(k+1)} = (1-a)\, C^{\mathsf{T}}\, \vec{t}^{\,(k)} + a\, \vec{p}, \qquad \text{stop when } \big\lVert \vec{t}^{\,(k+1)} - \vec{t}^{\,(k)} \big\rVert < \varepsilon
```

**Distributed form, for one peer i** (Sepandar)

```math
t_i^{(k+1)} = (1-a)\left(c_{1i}\, t_1^{(k)} + c_{2i}\, t_2^{(k)} + \dots + c_{ni}\, t_n^{(k)}\right) + a\, p_i
```

**Peer selection** (Sepandar)

```math
P(\text{pick peer } i) = \frac{t_i}{\sum_{j} t_j} \quad \text{(with a 10\% chance to pick a peer whose } t = 0\text{)}
```

The same loop as pseudo-code:

```
t = p
repeat
    t_new = (1 − a) · Cᵀ · t + a · p
    delta = |t_new − t|
    t = t_new
until delta < ε
```

| Symbol | Meaning |
| --- | --- |
| sat(i,j) | Number of good transactions that peer i had with peer j |
| unsat(i,j) | Number of bad transactions (wrong, tampered or interrupted) that i had with j |
| s\_ij | Local trust of i in j. It can be negative. |
| c\_ij | Normalised local trust. Range 0 to 1. Each row of C adds up to 1. |
| C | The n × n matrix of all c\_ij. Cᵀ is its transpose. |
| p | Pre-trusted vector. p\_j = 1/\|P\| if j is pre-trusted, else 0. |
| a | Weight given to pre-trusted peers in each step. The paper gives no value, only a < 1. |
| t(k) | Vector of global trust after k steps. Its values add up to 1. |
| ε | Stop limit for the iteration |

**Worked example (sample values).** Four agents share a task queue. A is pre-trusted. D is a bad worker. a = 0.15, ε = 0.0001.

Counts of good / bad tasks that each row agent saw from each column agent:

| Rater ↓ / Worker → | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | — | 8 / 0 | 6 / 0 | 1 / 5 |
| B | 5 / 0 | — | 5 / 1 | 2 / 4 |
| C | 4 / 0 | 6 / 0 | — | 0 / 3 |
| D | 2 / 0 | 2 / 0 | 2 / 0 | — |

Step 1 for row A: s\_AB = 8 − 0 = 8, s\_AC = 6 − 0 = 6, s\_AD = 1 − 5 = −4.<br>
Step 2 for row A: max(−4, 0) = 0, so the sum is 8 + 6 + 0 = 14. <br>
c\_AB = 8/14 = 0.571, <br>
c\_AC = 6/14 = 0.429, <br>
c\_AD = 0. <br>

Step 3, from t(0) = (1, 0, 0, 0). For example, step 1 for agent B: t\_B = 0.85 × (c\_AB × 1) + 0.15 × 0 = 0.85 × 0.571 = 0.486.

| k | t\_A | t\_B | t\_C | t\_D | change |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.150 | 0.486 | 0.364 | 0 | 1.700 |
| 2 | 0.503 | 0.259 | 0.238 | 0 | 0.706 |
| 3 | 0.353 | 0.366 | 0.281 | 0 | 0.300 |
| 4 | 0.418 | 0.315 | 0.267 | 0 | 0.130 |
| 14 | **0.398** | **0.331** | **0.270** | **0** | 0.00007 |

**Understanding result.**

- Each value is a share of all trust. The four values add up to 1. So the range is 0 to 1, and higher is better.
- There is no fixed "good" line. Compare each value to the even share, 1/n = 0.25. A, B and C are above 0.25. D is at 0.
- D gets exactly 0 because no agent has a positive balance with D. D gave good ratings to the others, but that does not help D.
- A is highest partly because it is pre-trusted. The a·p term adds 0.15 to A in each step.
- The value does not converge to 0 or 1 for a normal agent. It converges to a stable share. Here it took 14 steps. The paper reports fewer than 10 steps with 1,000 peers (Sepandar).
- If you add more agents, all shares get smaller. A score of 0.27 in a 4-agent system and 0.27 in a 100-agent system do not mean the same thing.

**Explanation.** EigenTrust asks: "if I follow trust links at random, how often do I land on this agent?" Each agent first rates the agents it worked with. Bad results cancel good results. Negative balances become 0. Each agent then splits its trust over the agents it rated, so each row adds up to 1. The power iteration passes trust along these links many times. An agent that trusted agents trust gets a large share. An agent nobody trusts gets 0. The pre-trusted peers act as a fixed anchor. In each step a small part of the trust returns to them. This stops a closed group of bad agents from keeping trust inside the group. The result is a ranking, not a probability. It tells you who is more trusted than whom. It does not tell you if one agent is safe to use.

**Papers cited in A.1**

- **Sepandar** — *The EigenTrust Algorithm for Reputation Management in P2P Networks* (S. D. Kamvar, M. T. Schlosser, H. Garcia-Molina; WWW 2003)

### A.2 Limitations and assumptions

| Limitations | Assumptions |
| --- | --- |
| • Negative balances become 0. So "never worked with" and "always bad" look the same (Sepandar). | • Raters report the truth. The basic version also lets each peer compute its own score (Sepandar). |
| • s = sat − unsat ignores volume. 20/0 and 520/500 give the same s (Xinxin 2012). | • At least one pre-trusted peer exists, and no pre-trusted peer is malicious. The paper calls this "essential" (Sepandar). |
| • No time. A rating from a year ago has the same weight as a rating from today (Kevin, p. 12). | • An agent's behaviour stays the same over time. |
| • The score is relative. It has no threshold to say "safe" (Jonathan, p. 272). | • Identities do not change. Sybil attacks are "not measured" (Sepandar). |
| • Newcomers start at 0. They get work only through a 10% random pick (Sepandar). | • The receiver can tell if a result is good (for files: authentic or not) (Sepandar). |
| • One rating type only (good/bad). It cannot tell "slow" from "wrong" from "crashed". | • A good worker is also an honest rater. Trust in work is used as trust in ratings (Sepandar). |
| • The secure version needs M score managers on a Distributed hash table. A collective above \~40% can affect the vote (Sepandar). | • Most score managers are honest (majority vote) (Sepandar). |
| • Sparse links leave many agents at 0. Dense links help bad agents more (Xinxin 2012) | • The trust graph is connected enough for the iteration to reach every agent. |

**Papers cited in this table**

- **Sepandar** — *The EigenTrust Algorithm for Reputation Management in P2P Networks* (S. D. Kamvar, M. T. Schlosser, H. Garcia-Molina; WWW 2003)
- **Xinxin 2012** — *EigenTrust++: Attack Resilient Trust Management* (X. Fan, L. Liu, M. Li, Z. Su; CollaborateCom 2012)
- **Kevin** — *A Survey of Attack and Defense Techniques for Reputation Systems* (K. Hoffman, D. Zage, C. Nita-Rotaru; ACM Computing Surveys 2009)
- **Jonathan** — *Resisting Sybils in Peer-to-peer Markets* (J. Traupman; IFIPTM 2007)

**Sample scenario : an overloaded honest worker.** Use the four agents from A.1. Agent C is an honest edge node. A traffic burst overloads C for five minutes. C fails 4 tasks for A and 4 tasks for B. The failures are not C's fault.

- EigenTrust records 8 more bad tasks. A's balance with C drops from 6 to 2. B's balance with C drops from 4 to 0.
- B's row now gives C nothing. To EigenTrust, B now looks like it never used C.
- C's global trust drops from **0.270 to 0.088**. That is a 67% drop. A and B go up to 0.516 and 0.396.
- After the burst, C is healthy again. But the 8 failures never fade, because there is no time weight. C can only out-earn them with new good tasks.
- C now gets fewer tasks, because selection follows the score. So C recovers slowly.
- D is a bad worker and is still at 0. EigenTrust cannot show that C had a short problem and D has a real problem. Both are just "low".

**What must be true for EigenTrust to work.**

- *Are all messages current?* EigenTrust does not ask. It uses the counts it has. Old counts are never removed.
- *Are all messages truthful?* The basic version assumes yes. The secure version assumes that most score managers are honest. It still trusts the ratings that raters send.
- *Is every failure the worker's fault?* Yes. Each failure is a bad rating for the worker.
- *Is each identity one real agent?* Yes. Fake identities are out of scope.
- *Is at least one agent fully trusted from the start?* Yes. Without pre-trusted peers, a group can capture the system.

### A.3 How faults get identified

EigenTrust does not identify faults. It does not raise an alert. It does not name the type of fault, for example "collusion" or "whitewashing". It only gives a lower score. A low score can mean a bad worker, an overloaded worker, a new worker, or a worker nobody has used. The secure version has one small check: score managers vote, and a manager that disagrees with the majority is outvoted (Sepandar). This finds a wrong score manager. It does not find a lying rater.

Other papers add detection on top of EigenTrust. One study uses traffic patterns to find colluders in a real system (Qiao). EigenTrust++ uses rating similarity to find raters who disagree with you (Xinxin 2012).

**Papers cited in A.3**

- **Sepandar** — *The EigenTrust Algorithm for Reputation Management in P2P Networks* (S. D. Kamvar, M. T. Schlosser, H. Garcia-Molina; WWW 2003)
- **Qiao** — *An Empirical Study of Collusion Behavior in the Maze P2P File-Sharing System* (Q. Lian, Z. Zhang, M. Yang, B. Y. Zhao, Y. Dai, X. Li; ICDCS 2007)
- **Xinxin 2012** — *EigenTrust++: Attack Resilient Trust Management* (X. Fan, L. Liu, M. Li, Z. Su; CollaborateCom 2012)

### A.4 How it handles faults

| Fault | Available solutions | Paper |
| --- | --- | --- |
| Bad-service workers | Built in. Bad results lower the balance. The global score goes to 0. Selection is by score, so the worker gets few tasks. With 40% malicious peers, bad downloads fall to \~10%, compared with 87% without EigenTrust. | Sepandar (threat A) |
| Lying feedback, alone | Built in: a rating counts in proportion to the rater's global trust. Add-on: weight ratings by similarity to your own ratings (EigenTrust++). Note: lies from high-trust peers still hurt. At 40% dishonest feedback, EigenTrust can be worse than no trust system. | Sepandar, Xinxin 2012, |
| Lying feedback, colluding | Built in: pre-trusted peers break closed groups. Secure version: majority vote of score managers. Weak against camouflage: worst case \~28% bad downloads at f = 50%. Weak against Sybil cliques: 50 fake identities more than doubled one attacker's score. In real data, colluders sat in the high-trust band. Add-ons: Relative Rank and RAW random walk; traffic-concentration detector; threshold-controlled propagation. | Sepandar,Jonathan, pp. 272–283; Qiao; Xinxin 2012,Xinxin 2019 |
| Oscillating behaviour | None in EigenTrust. Time is not modelled. Add-ons: TrustGuard PID score with fading memory; short-term history. | Kevin, p. 12; Mudhakar, Michal, |
| Re-entry and whitewashing | Partial. A new identity starts at 0, so it gains nothing. But a bad identity is also near 0, so it loses nothing by leaving. Sybil attacks are not handled; the paper suggests an entry cost. Add-ons: entry cost; adaptive stranger policy; Sybil-proof design rules. | Sepandar, Kevin, pp. 9–10; Michal, ; Alexander, |
| Delayed or reordered feedback | None. Ratings have no timestamp. Delay lets an attacker cheat before ratings arrive. Proposed mitigations: decay, more communication. Reordering: no paper. s = sat − unsat is a sum, so order should not change the final value. Only delay matters. | Sean |
| Honest workers judged on stale information | None. Old ratings never fade. Scores update only after new tasks. Add-ons: proactive challenge tasks (trust tracker); time decay. | Kevin, p. 12; Matthew,  Sean |
| Crash and churn | Secure version: M replica score managers; a leaving manager passes its data to a Distributed hash table neighbour. A crash without hand-off relies on the other replicas. Add-ons: gossip aggregation (churn claimed, not tested); ROCQ stable over a wide range of churn. | Sepandar,  Kevin, p. 10; Runfang, Anurag |

**Papers cited in this table**

- **Sepandar** — *The EigenTrust Algorithm for Reputation Management in P2P Networks* (S. D. Kamvar, M. T. Schlosser, H. Garcia-Molina; WWW 2003)
- **Xinxin 2012** — *EigenTrust++: Attack Resilient Trust Management* (X. Fan, L. Liu, M. Li, Z. Su; CollaborateCom 2012)
- **Xinxin 2019** — *Decentralized Trust Management: Risk Analysis and Trust Aggregation* (X. Fan et al.; arXiv 2019) — read from a search extract only
- **Jonathan** — *Resisting Sybils in Peer-to-peer Markets* (J. Traupman; IFIPTM 2007)
- **Qiao** — *An Empirical Study of Collusion Behavior in the Maze P2P File-Sharing System* (Q. Lian et al.; ICDCS 2007)
- **Kevin** — *A Survey of Attack and Defense Techniques for Reputation Systems* (K. Hoffman, D. Zage, C. Nita-Rotaru; ACM Computing Surveys 2009)
- **Mudhakar** — *TrustGuard: Countering Vulnerabilities in Reputation Management for Decentralized Overlay Networks* (M. Srivatsa, L. Xiong, L. Liu; WWW 2005)
- **Michal** — *Robust Incentive Techniques for Peer-to-Peer Networks* (M. Feldman, K. Lai, I. Stoica, J. Chuang; ACM EC 2004)
- **Alexander** — *Achieving Sybil-Proofness in Distributed Work Systems* (A. Stannat, C. U. Ileri, D. Gijswijt, J. Pouwelse; AAMAS 2021)
- **Sean** — *The Reputation Lag Attack* (S. Sirur, T. Muller; IFIPTM 2019)
- **Matthew** — *Trust Trackers for Computation Offloading in Edge-Based IoT Networks* (M. Bradbury, A. Jhumka, T. Watson; IEEE INFOCOM 2021)
- **Runfang** — *Gossip-based Reputation Aggregation for Unstructured Peer-to-Peer Networks* (R. Zhou, K. Hwang; IPDPS 2007)
- **Anurag** — *Reputation Management: Experiments on the Robustness of ROCQ* (A. Garg, R. Battiti, R. Cascella; Univ. Trento Tech. Rep. DIT-05-087, 2005)

### A.5 Can it be adapted for a shared pull-based queue in decentralised systems?

**Maybe.**

- **What fits.** EigenTrust gives one score per agent. All agents can see this score. A shared queue also needs one view that all agents share. The distributed form works without a central server (Sepandar, §4.6).
- **What changes.** In file sharing, the requester picks a peer. In a pull queue, the worker picks the task and the first claim wins. So nobody "selects" a worker.  the score must be used in a different way. For example, it can set how many tasks an agent may claim, how long a claim lasts, or how often its results get checked.
- **What does not fit.** The score is relative and has no threshold (Jonathan, p. 272). A queue rule like "block agents below X" needs a fixed scale. You must add one. Also, pre-trusted peers are a form of central trust. Because of them, EigenTrust "cannot be regarded as fully distributed" (Alexander, p. 1264).
- **Result.** The core maths can be used. The selection step, the threshold and the time handling must be added.

**Papers cited in A.5**

- **Sepandar** — *The EigenTrust Algorithm for Reputation Management in P2P Networks* (S. D. Kamvar, M. T. Schlosser, H. Garcia-Molina; WWW 2003)
- **Jonathan** — *Resisting Sybils in Peer-to-peer Markets* (J. Traupman; IFIPTM 2007)
- **Alexander** — *Achieving Sybil-Proofness in Distributed Work Systems* (A. Stannat, C. U. Ileri, D. Gijswijt, J. Pouwelse; AAMAS 2021)

### A.6 Can it be adapted for a shared pull-based queue in a decentralised MAS for edge–cloud workload allocation?

**Huge Maybe, but not in its basic form.**

- **Positive.** Cloud nodes are a natural set of pre-trusted peers. They are more stable and better managed than edge nodes. This could fit the a·p term well.
- **Positive.** The shared context is an append-only log that all agents read. Each agent can compute t from the same log. This can replace the Distributed hash table score managers. (This moves the risk to the log: an agent can write false entries.)
- **Negative.** Edge nodes overload often. The A.2 scenario shows that EigenTrust treats overload as malice and never forgets it.
- **Negative.** Edge links have delay. EigenTrust has no answer to delayed feedback (Sean).
- **Negative.** Edge churn is high. Each global update needs many rounds over all agents. A gossip version needed 15 cycles and 28 gossip steps at 1,000 nodes (Runfang).
- **Result.** Use it only with: (1) time decay, (2) a way to split overload from bad work, (3) cloud nodes as pre-trusted anchors, and (4) a fixed threshold for claim limits.

**Papers cited in A.6**

- **Sean** — *The Reputation Lag Attack* (S. Sirur, T. Muller; IFIPTM 2019)
- **Runfang** — *Gossip-based Reputation Aggregation for Unstructured Peer-to-Peer Networks* (R. Zhou, K. Hwang; IPDPS 2007)



## Part B : PeerTrust

PeerTrust gives a trust value to a peer from the feedback about its recent transactions (Li). Each feedback is weighted by how credible the rater is, and by the context of the transaction. Unlike EigenTrust, each peer can compute its own, personal view.

### B.1 Maths

**General formula** (Li, Eq. 1, p. 844)

$$T(u) = \alpha \sum_{i=1}^{I(u)} S(u,i)\cdot Cr\big(p(u,i)\big)\cdot TF(u,i) \;+\; \beta\cdot CF(u)$$

**Credibility, option 1 — Trust Value based (TVM)** (Li, Eq. 3, p. 845)

$$Cr\big(p(u,i)\big) = \frac{T\big(p(u,i)\big)}{\sum_{j=1}^{I(u)} T\big(p(u,j)\big)}$$

**Credibility, option 2 — Personalized Similarity (PSM)** (Li, Eq. 4–5, p. 845)

$$Cr\big(p(u,i)\big) = \frac{Sim\big(p(u,i),\, w\big)}{\sum_{j=1}^{I(u)} Sim\big(p(u,j),\, w\big)}$$

$$Sim(v,w) = 1 - \sqrt{\frac{\sum_{x \in IJS(v,w)} \big(\overline{S}(v,x) - \overline{S}(w,x)\big)^2}{\lvert IJS(v,w) \rvert}}$$

**Adaptive time window** (Li, Algorithm 5, pp. 848–849)

$$T_{\text{used}}(u) = \begin{cases} T_s(u) & \text{if } T(u) - T_s(u) > \delta \\ T(u) & \text{otherwise} \end{cases} \qquad \text{(paper: } T \text{ over the last } I = 100,\; T_s \text{ over the last } I_s = 20 \text{ transactions)}$$

**TF kept in the range 0 to 1 (our form, for Worked example 2)**

$$T(u) = \frac{\sum_{i} S(u,i)\cdot Cr\big(p(u,i)\big)\cdot TF(u,i)}{\sum_{i} Cr\big(p(u,i)\big)\cdot TF(u,i)}$$

| Symbol | Meaning |
| --- | --- |
| T(u) | Trust value of peer u. Range 0 to 1. |
| I(u) | Number of transactions of u in the recent window |
| S(u,i) | Normalised satisfaction that u got in transaction i. Range 0 to 1. "How well a peer fulfilled its part of the service agreement" (Li). |
| S̄(v,x) | Average satisfaction that v gave to peer x |
| p(u,i) | The partner (rater) in transaction i |
| Cr(·) | Credibility of that rater. All Cr values for u add up to 1. |
| TF(u,i) | Transaction context factor: size, category or time of the transaction (Li, p. 846) |
| CF(u) | Community context factor, for example a reward for giving feedback (Li, Eq. 7) |
| α, β | Weights of the two parts |
| w | The peer that computes the trust (the "me" in PSM) |
| IJS(v,w) | Set of peers that both v and w have rated |
| T\_s(u) | Trust over the short window |
| δ | Drop limit that switches to the short window |

**Worked example 1 — TVM (sample values).** Worker u did 5 tasks. Use α = 1, β = 0, TF = 1.

| Task | S (1 = good, 0 = bad) | Rater's trust T(p) | Cr = T(p) / 3.6 |
| --- | --- | --- | --- |
| 1 | 1 | 0.9 | 0.250 |
| 2 | 1 | 0.8 | 0.222 |
| 3 | 0 | 0.2 | 0.056 |
| 4 | 1 | 0.9 | 0.250 |
| 5 | 1 | 0.8 | 0.222 |

The sum of rater trust is 0.9 + 0.8 + 0.2 + 0.9 + 0.8 = 3.6. T(u) = 1×0.250 + 1×0.222 + 0×0.056 + 1×0.250 + 1×0.222 = **0.944**. A plain average gives 4/5 = **0.80**.

**Worked example 2 — add TF (our sample).** Tasks 2 and 5 were small, so TF = 0.5. All others have TF = 1. With the "our form" formula above: top = 0.9 + 0.4 + 0 + 0.9 + 0.4 = 2.6 (using raw rater trust, which gives the same ratio). Bottom = 0.9 + 0.4 + 0.2 + 0.9 + 0.4 = 2.8. T(u) = 2.6 / 2.8 = **0.929**. The two small good tasks now count less, so the bad task counts a little more.

**Worked example 3 — PSM similarity (sample values).** Raters v and w both rated workers x, y, z. Average ratings: v = (0.9, 0.8, 1.0), w = (0.1, 0.9, 0.2). Squared gaps = 0.64, 0.01, 0.64. Mean = 1.29 / 3 = 0.43. √0.43 = 0.656. **Sim = 1 − 0.656 = 0.344**.

**Worked example 4 — adaptive window (sample values).** T = 0.87, T\_s = 0.60, δ = 0.1. T − T\_s = 0.27 > 0.1. So PeerTrust uses **0.60**.

**Understanding the results.**

- T(u) is in the range 0 to 1. Higher is better. 1 means every credible rater was fully satisfied.
- Unlike EigenTrust, the value is absolute. It does not get smaller when more agents join. So you should be able to set a fixed line, for example "claim only if T > 0.7". 
- Example 1: 0.944 is higher than 0.80 because the only bad rating came from a low-trust rater. This is good if that rater lies. It is bad if that rater told the truth. TVM cannot tell which.
- Example 3: Sim is in the range 0 to 1 when ratings are in 0 to 1. 1 means the raters agree fully. 0.344 means w rates very differently from v. So v gives w's feedback little weight.
- Example 4: the score does not converge to a fixed value. It follows recent behaviour. A drop is used at once. A rise is used only when the long window catches up. The paper calls this "hard to build, easy to drop" (Li, §4.3).

**Explanation.** PeerTrust adds up the satisfaction from a worker's recent tasks. It does not trust every rating the same. Each rating is weighted by the rater's credibility. TVM says "trust raters who are trusted". PSM says "trust raters who rate like me". PSM is personal: two agents can give the same worker different scores. Each rating can also be weighted by the transaction context TF, so a large task counts more than a small task. The community factor CF adds a bonus, for example for agents that give feedback. Last, the adaptive window compares the long-term score with the short-term score. If the short-term score is much lower, PeerTrust uses it. This makes it fast to punish a worker that starts to misbehave.

**Papers cited in B.1**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)

### B.2 Limitations and assumptions

| Limitations | Assumptions |
| --- | --- |
| • Whitewashing is open. "Peers can easily discard their old identity" (Li, p. 855). | • Each identity is long-lived. |
| • A one-time large attack is not stopped (Li). | • Bad behaviour shows up in many small transactions. |
| • TVM fails above 50% malicious peers: "error becomes 100 percent when k > 50%". Under collusion, TVM and plain averaging fail fully (Li). | • Honest raters are the majority (TVM), or honest raters rate alike (PSM). |
| • PSM needs common partners (IJS). With few shared partners, Sim is weak or empty. | • Agents rate many of the same workers. |
| • Satisfaction S is not defined in detail. Each system must choose how to measure it. | • The rater can measure satisfaction correctly (Li). |
| • Newcomers get a default value (Li). | • The default value does not reward a new identity. |
| • Window sizes (100, 20) and δ are set by hand (Li). | • Behaviour changes are slow enough to show in 20 tasks. |
| • Cost. TVM with dynamic computation is O(N). PSM needs \~100 lookups per evaluation (Li, p. 853). | • Agents have enough network and CPU for the lookups. |
| • Churn and feedback delay are not tested (Li)| • Feedback is stored at once and is always available. Feedback is signed (Li). P-Grid replicas are mostly honest (Li). |

**Papers cited in this table**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)

**Sample scenario — the overloaded honest worker again.** Agent C did 100 tasks. Before the burst, T = 0.95 and T\_s = 0.95.

- The burst makes C fail 8 of its last 20 tasks. Now T = 0.87 and T\_s = 0.60.
- 0.87 − 0.60 = 0.27. This is more than δ = 0.1. So C's trust becomes 0.60 at once.
- If the queue only lets agents with T > 0.7 claim tasks, C is now blocked.
- This is the same rule that stops an oscillating attacker. PeerTrust cannot tell the overload from an attack.
- Recovery: after 20 good tasks, T\_s = 1.0 and T is about 0.95, so PeerTrust uses T again. Recovery is faster than in EigenTrust. But C must get 20 tasks while it has a low score.
- TF could hold "node load" as context. The paper does not do this. TF is about the transaction (size, category, time), not the worker's state.

**What must be true for PeerTrust to work.**

- *Are all messages current?* It assumes so. The window is by transaction count, so a late feedback falls into the wrong place.
- *Are all messages truthful?* No. PeerTrust expects some lies and weights them down. But it assumes that honest raters are the majority (TVM) or that honest raters agree with each other (PSM).
- *Is every failure the worker's fault?* Yes. S has no field for the cause.
- *Is each identity one real agent?* Yes. Whitewashing is a stated open problem.
- *Is the feedback store reliable?* Yes. Feedback is signed and kept on r = 4 replicas with a majority vote.

### B.3 How faults get identified

PeerTrust identifies two things, but only in part.

- **A sudden drop in behaviour.** The adaptive window checks T − T\_s > δ. This is a simple detector for milking and oscillation (Li, §4.3). It does not name the cause. Overload and attack look the same.
- **A rater who disagrees with you.** A low PSM similarity shows that a rater rates in a different way (Li, Eq. 5). It does not prove that the rater lies. You may be the odd one.

PeerTrust does not identify collusion groups, whitewashing, delayed feedback, stale data or churn.

**Papers cited in B.3**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)

### B.4 How it handles faults

| Fault | Available solutions | Paper |
| --- | --- | --- |
| Bad-service workers | Built in. Low satisfaction gives a low T. Without collusion, TVM works up to 50% malicious peers. | Li |
| Lying feedback, alone | Built in. TVM or PSM credibility weights each rating. | Li, Eq. 3–5 |
| Lying feedback, colluding | Built in: PSM. In tests, PSM stayed robust while TVM and plain averaging failed (success 0). Add-ons: signed transaction proofs against fake transactions; max-flow reputation against false praise. | Li, Michal|
| Oscillating behaviour | Built in: adaptive time window. Tested on milking, building and oscillating peers (trends only). Add-on: TrustGuard PID score with fading memory. | Li, Fig. 5; Mudhakar |
| Re-entry and whitewashing | None. Stated as an open problem. Add-ons: entry cost; low start value; adaptive stranger policy. | Li, Kevin, pp. 9–10; Michal |
| Delayed or reordered feedback | None. TF can include a timestamp, but the paper gives no rule for late feedback. Delay lets an attacker cheat before feedback arrives. | Li,  Sean,  |
| Honest workers judged on stale information | Partial. The short window makes recent tasks count most. There is no check of an agent that gets no tasks. Add-on: proactive challenge tasks. | Li,  Matthew |
| Crash and churn | Partial. Feedback is kept on r = 4 P-Grid replicas, with majority vote or median. Churn is not tested. Add-ons: replication and gossip; ROCQ churn results. | Li,  Algorithm 6; Kevin, p. 10|

**Papers cited in this table**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)
- **Mudhakar** — *TrustGuard: Countering Vulnerabilities in Reputation Management for Decentralized Overlay Networks* (M. Srivatsa, L. Xiong, L. Liu; WWW 2005)
- **Michal** — *Robust Incentive Techniques for Peer-to-Peer Networks* (M. Feldman, K. Lai, I. Stoica, J. Chuang; ACM EC 2004)
- **Kevin** — *A Survey of Attack and Defense Techniques for Reputation Systems* (K. Hoffman, D. Zage, C. Nita-Rotaru; ACM Computing Surveys 2009)
- **Sean** — *The Reputation Lag Attack* (S. Sirur, T. Muller; IFIPTM 2019)
- **Matthew** — *Trust Trackers for Computation Offloading in Edge-Based IoT Networks* (M. Bradbury, A. Jhumka, T. Watson; IEEE INFOCOM 2021)
- **Anurag** — *Reputation Management: Experiments on the Robustness of ROCQ* (A. Garg, R. Battiti, R. Cascella; Univ. Trento Tech. Rep. DIT-05-087, 2005)

### B.5 Can it be adapted for a shared pull-based queue in decentralised systems?

**Yes, with changes.**

- **Fits.** Feedback is per transaction. A completed task in the queue is one transaction. Each completion entry in the shared log could carry S, the rater and TF. 
- **Fits.** The score is absolute (0 to 1). So the queue can use fixed rules, for example claim limits or claim times by trust band.
- **Fits.** PSM is personal. It needs no pre-trusted peers. It also works when there is no central server.
- **Fits.** TF can hold task context: size, deadline, task type. The paper allows this (Li).
- **Change needed.** In a pull queue, someone must give S. In file sharing, the requester gives S. In the queue, the agent that posted the task, or a verifier, must give it. 
- **Change needed.** PSM needs agents to rate the same workers. In a queue where each task has one owner, overlap can be small.
- **Change needed.** Whitewashing is open, so the queue needs an entry rule.

**Papers cited in B.5**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)

### B.6 Can it be adapted for a shared pull-based queue in a decentralised MAS for edge–cloud workload allocation?

**Maybe.**

- **Positive.** All the B.5 fits stay true. TF can also hold edge–cloud context, for example task size against node tier.
- **Positive.** The shared context log(idea from DeLM) could replace P-Grid storage. All agents read the same feedback.
- **Negative.** The adaptive window punishes honest overload at once (B.2 scenario). Edge overload is common.
- **Negative.** PSM needs about 100 lookups per evaluation (Li). This is heavy for small edge devices. Cached (approximate) computation is cheaper, about O(log N) times the replicas.
- **Negative.** Churn and delay are not tested. Both are normal at the edge.
- **Result.** PeerTrust is a better base than EigenTrust for this target. It needs: a context field for node state, an entry rule against whitewashing, and a rule for late feedback.

**Papers cited in B.6**

- **Li** — *PeerTrust: Supporting Reputation-Based Trust for Peer-to-Peer Electronic Communities* (L. Xiong, L. Liu; IEEE Transactions on Knowledge and Data Engineering 2004)