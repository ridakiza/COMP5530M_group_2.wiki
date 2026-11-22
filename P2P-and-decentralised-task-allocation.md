## 1. Research Scope

My research examines **P2P and other decentralised architectures for task allocation**, including examples from multi-agent systems, cloud, edge and IoT computing.

The investigation considers:

- Who makes allocation decisions.
- Where waiting tasks reside.
- How nodes transfer work.
- Communication, performance and reliability trade-offs.

## 2. Research Overview

<img width="650"  alt="Architecture research hierarchy and comparisons" src="https://github.com/user-attachments/assets/35f963e3-20f5-4d88-884a-dff274a3792e" />


Three design choices should be recorded separately:

| Design choice | Question |
|---|---|
| **Decision authority** | Does a central scheduler, individual peer or combination make decisions? |
| **Queue ownership** | Do tasks wait in separate local queues or a common pool? |
| **Allocation direction** | Does a busy node send work, or does an available worker request it? |

These categories overlap. A system can use local queues and work stealing while retaining central coordinating components.

## 3. P2P Task Allocation

In a P2P design, nodes make allocation decisions locally and communicate with peers.

Two important approaches are **forwarding incoming requests** and **pulling waiting work from peer-owned queues**.

### 3.1 Peer Forwarding

The node receiving a request decides whether to execute it locally or forward it.

| System | How it works | Important findings |
|---|---|---|
| **[DFaaS](https://marcosavi.altervista.org/Papers/2021_CloudNet_DFaaS.pdf)** | Each node contains an agent, HAProxy and OpenFaaS. Agents exchange feedback through libp2p and configure their proxies to route requests locally or to peers. | Demonstrates decentralised coordination using established components. Decisions depend on exchanged information, and evaluation is preliminary. |
| **[P2PFaaS](https://doi.org/10.1016/j.softx.2022.101290)** | A local scheduler manages a queue and chooses execution, forwarding or rejection. Discovery uses gossip; an optional learner supports reinforcement learning. Function containers execute application code. | Provides a modular framework for real-device experiments. A receiving peer applies its own policy, so forwarding does not guarantee acceptance. Crash recovery and dishonest-peer protection are not established. |

Both described flows are **push-based**: the node holding the incoming request initiates forwarding.

DFaaS separates agent decisions from proxy routing. P2PFaaS handles scheduling and forwarding through a custom scheduler service.

### 3.2 Local Queues and Work Stealing

Each worker maintains waiting work locally. An available worker initiates a request to obtain work from another worker.

| Reference | How it works | Important findings |
|---|---|---|
| **[Foundational work stealing](https://www.cs.utexas.edu/~venkatar/sys_perf_analysis/ws_theory.pdf)** | Each processor owns a double-ended queue. The owner uses the bottom; an idle processor selects a random victim and takes ready work from the top. | Provides theoretical guarantees for structured multithreaded computations. It does not establish recovery or performance on unreliable edge networks. |
| **[ExDe](https://atlarge-research.com/pdfs/2024-fgcs-exde-design-space.pdf)** | Explores scheduling architectures through simulation. In its decentralised stealing variant, an empty worker contacts two random schedulers and obtains queued work from the busier one. | Stealing can reduce waiting but increase input-data and coordination costs. Some slow completions improve while median slowdown worsens in some configurations. |
| **[QoS-aware IoT work stealing](https://doi.org/10.1007/s11276-026-04186-4)** | Underloaded devices request bounded batches. Admission checks resources and predicted QoS, guard reservations protect primary workloads, and leases track temporary ownership. | Adds suitability checks and recovery mechanisms. Evaluation uses simulation. An orchestrator and aggregator remain, and recovery assumes task records survive device failure. |

**Main trade-off:** moving work helps only when the benefit outweighs additional communication, data-access and execution costs.

Work stealing usually redistributes **waiting work**, rather than migrating a task already executing.

## 4. Supporting Mechanisms

| Mechanism | What it adds | Limitation |
|---|---|---|
| **Discovery** | Finds peers and their addresses. | Finding a peer does not establish capacity or trustworthiness. |
| **Monitoring** | Measures queue length, resources and performance. | Measurements consume resources and become outdated. |
| **Heartbeats** | Indicate recent participation. | Missing messages can reflect delay rather than failure. |
| **Gossip** | Spreads information through repeated peer exchanges. | Updates take time to propagate. |
| **Leases** | Give temporary responsibility for tasks. | Recovery also requires retained task records and duplicate-result handling. |

**Availability and trustworthiness are different.** A node can send heartbeats while reporting false capacity or returning incorrect results.

The foundational [gossip failure-detection paper](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/Gossip%20Style%20Failure.pdf) assumes processes do not lie.

Sharing peer-status information does not turn separate local queues into a shared task pool.

## 5. Other Decentralised and Mixed Approaches

| Approach | Example and operation | Main trade-off |
|---|---|---|
| **Negotiation** | **[Contract Net](https://reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf):** a task owner announces work, suitable nodes submit bids, and the owner awards the task. Manager and contractor are roles for individual tasks. | Explicit capability matching, with additional messaging and decision delay. |
| **Hierarchical or layered organisation** | **[Mesos](https://www.usenix.org/legacy/events/nsdi11/tech/full_papers/Hindman.pdf):** a master offers resources to framework schedulers, which choose tasks to launch. | Divides responsibilities but retains a coordinating service. |
| **Hybrid organisation** | **[Hawk](https://files.usenix.org/s3fs-public/cdn/atc15-paper-delgado_update.pdf):** centralised scheduling for long jobs, distributed scheduling for short jobs and stealing for short tasks. | Adapts scheduling to workloads but adds classification and coordination choices. |

Hierarchical and hybrid systems should be assessed by **which decisions remain centralised**. They should not automatically be labelled fully decentralised.

## 6. Selected Centralised Comparison

A **manager–worker architecture** provides a useful baseline: a central scheduler controls task placement across workers.

This can simplify coordination and provide broader resource information. Limitations include scheduling bottlenecks and dependence on the coordination service.

Further centralised systems and the detailed research split remain to be agreed with Adrian.

## 7. Architecture Comparison

The following table summarises the architectures and allocation approaches investigated. Their performance and reliability depend on the implementation and workload.

| Approach | Who decides allocation? | Where does work wait? | How is work obtained? | Main advantage | Main limitation |
|---|---|---|---|---|---|
| **Central manager–workers — baseline** | A central scheduler | Central backlog; workers may also buffer tasks | Scheduler assigns tasks to workers | Easier coordination and broader resource visibility | Scheduler dependency and possible bottleneck |
| **P2P forwarding — DFaaS and P2PFaaS** | Each node’s agent or scheduler | At individual nodes; queue details vary | A node forwards incoming requests to a peer | Local decisions and use of peers’ spare capacity | Outdated information, forwarding costs and possible rejection |
| **P2P local queues with work stealing** | Available workers select peers and initiate transfers | Separate worker-local queues | Workers request or claim waiting work from peers | Uses spare capacity and reduces waiting at busy nodes | Failed requests, data-transfer costs and ownership/recovery requirements |
| **Negotiation — Contract Net** | Each task’s manager evaluates willing bidders | Locally with the task manager before award | Task announcement, bidding and contract award | Matches tasks to willing and capable peers | Additional messages and allocation delay |
| **Hierarchical / layered — Mesos** | Resource allocator and framework schedulers | Framework-managed task backlogs | Master offers resources; frameworks choose tasks to launch | Divides responsibilities and supports framework-specific policies | Dependence on coordinating services |
| **Hybrid — Hawk** | Central scheduler for long jobs; distributed schedulers for short jobs | Worker queues | Different scheduling paths, with stealing for short tasks | Adapts allocation to workload characteristics | Workload classification, coordination complexity and remaining central dependencies |

## 8. Findings to Compare with Adrian

Use the following criteria for both investigations:

| Criterion | What to record |
|---|---|
| **Decision authority** | Who selects the executor? Is central coordination required? |
| **Task ownership** | Where do waiting tasks and ownership records reside? |
| **Allocation method** | Push, pull, negotiation or a combination? |
| **Overhead** | Monitoring, coordination messages and input-data transfer. |
| **Failure recovery** | What happens to unfinished tasks after failure? |
| **Trust support** | Where could reliability evidence influence allocation? |
| **Evaluation evidence** | Theory, simulation or real-device experiments? |

P2P architectures offer local decision-making and direct cooperation. Their main challenges include incomplete information, transfer costs and explicit ownership and recovery requirements.

**The architecture choice remains open.** Our comparison should establish which design best supports the group’s workload and investigation of unreliable nodes.

## Detailed Research Notes

For extended paper summaries, architecture diagrams, findings and limitations, see the supporting document:

[Read the detailed research notes (PDF)]()
[Architecture_Research.pdf](https://github.com/user-attachments/files/35232708/Architecture_Research.pdf)

