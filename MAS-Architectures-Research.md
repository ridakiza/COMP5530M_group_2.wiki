# DeLM (central queue and shared context decentralized model)

## Other types of models

- **Independent agents** run in parallel and select among their outputs:
  - They never wait, but they share nothing while they run, so each agent must rediscover the same faults, fixes, and dead ends on its own
- **Peer-communicating agents** exchange responses over synchronous rounds:
  - Seeing peers’ answers lets agents correct one another, but each round is a barrier: its duration is set by the slowest agent, so agents that finish early sit idle
  - These barrier waits are the straggler problem familiar from bulk-synchronous parallel computing
- **Centralized orchestration** A main agent decomposes the task, dispatches subtasks, waits for their outputs, and integrates the results:
  - The main agent idles while delegated work runs, and sub-agents, unaware of one another, cannot build on each other’s progress until the main agent relays it

## Shared Context (section 2.1)

- Append only log of reusable findings from all agents
- Can have either of the following types:
  - FACT: records a finding supported by observations
  - FAIL: records an approach or hypothesis that was contradicted
  - Completion Summary: records the result of a finished subtask

## Queue (section 2.2)

- Divides the work among agents
- Each item consists of a **subject** and a **free-text detail** where agents are instructed to state the intended output, its available inputs, the interface it shares with other work, and the earliest partial result it depends on
- Only instructed to create tasks only for:
  - required implementation
  - repair of a demonstrated defect
  - or a concrete open question the solution depends on
- Claims:
  - ***First claim wins***
  - Each agent holds at most one unfinished claim
  - Each claim is marked either:
    - open
    - claimed
    - done
  - Each claim includes the owner so each agent can see who is responsible for what and how much remains

## Advantages

- DELM is both faster and more accurate on long-horizon coding
- The gains also hold with a lightweight model on a standard benchmark
- DELM provides an effective way for scaling agents, enabling more agents to make more progress under a fixed time budget
- The gains come from coordination, not parallelism alone

## Limitations

- In certain settings, lower latency and Cost/Submission for DELM come with higher
Cost/Task. A natural-language shared context is also less suited to exact aggregation over structured
data, where DELM can be enhanced when combined with code-mediated execution

# LLM-based Multi-Agent Blackboard System for Information Discovery in Data Science

Research paper - [link](https://arxiv.org/html/2510.01285v1)

## Findings

- In this article they state the arch is decentralized but employ main and sub agents in a similar way to decentralized architectures
- **A central agent posts requests to a shared blackboard**
- autonomous subordinate agents–either responsible for a partition of the data lake or general information retrieval–volunteer to respond based on their capabilities
- Blackboard architecture substantially outperforms baselines, including RAG and the master–slave multi-agent paradigm, achieving between 13% to 57% relative improvement in end-to-end task success and up to a 9% relative gain in F1 score for data discovery over the best-performing baselines across both proprietary and open-source LLMs
- **Each agent has a data/access scope**
- Mentions that other people think **RAG (retrieval-augmented generation)** solves the large data lake analysis time, however, current retrieval techniques are known to perform poorly on tabular and domain-specific data
- Each helper agent independently evaluates whether it can respond to a request, considering its own capabilities, availability, cost, and other factors

## Main agent

- First reasons about what is the best next action and selects an action from a predefined action space, executes the action, observes the outcome, and appends the resulting observation to update the history
- The prompt used by the main agent is shown in Figure 6 in Appendix B
- The agent selects one of the following predefined actions in each step, executes them, and observe their outcomes:
  - Planning: In this action, the LLM decomposes the problem into smaller sub-problems and outlines a plan for addressing each of them
  - Reasoning: In this action, the LLM focuses on a specific aspect of the problem and explains its reasoning, analysis, or interpretation of the available observations and steps taken so far in this process
  - Executing Code: In this action, the agent generates python code, which is executed using a python interpreter. If the code runs successfully, the resulting outputs are returned to the agent for observation; otherwise, the agent receives the corresponding error messages
  - Requesting Help: In this action, the agent formulates a request for assistance from the sub-agents
  - Answering: In this action, the agent concludes the problem-solving process by generating a final program that produces the answer to the query. This action terminates the process, and the output of this step constitutes the final program

## Helper agents

- Two types of helper agents (section 3.2):
  - File Agent
  - Search Agent

## RAG (retrieval-augmented generation)

- Is an AI technique introduced in 2020 that connects large language models (LLMs) to external knowledge bases—such as databases, documents, or the web—before generating a response
- Instead of relying solely on pre-trained weights, the model looks up relevant facts first to produce more accurate, current, and verifiable answers
- How it works:
  - Indexing: Source documents are split into smaller chunks, converted into numerical vector embeddings, and stored in a searchable index or vector database.
  - Retrieval: When a user asks a question, a retriever searches the index (using vector similarity, keyword search, or both) to find the most relevant passages.
  - Augmentation: The retrieved passages are added alongside the user's prompt as context for the LLM.
  - Generation: The LLM uses both the prompt and the retrieved context to generate an answer, often citing the source material

## Advantages

- Improves scalability and flexibility by eliminating the need for a central coordinator to have prior knowledge of all sub-agents expertise
- **Reduces the time spent on agents analyzing large "data lakes"**

# Hybrid MAS architecture

Research paper - [link](https://arxiv.org/abs/2511.18258)

## Findings

- MAS with one orchestration LLM and multiple specialized agents each with a specific job
- MAS agents are often heterogeneous, and each agent performs different roles, have distinct capabilities and pursue varied goals
- **Agentic AI**: defined as autonomous, goal directed AI systems with reasoning, planning, memory, and tool-use capabilities
- LLM-based Orchestrator Agent provides strategic orchestration
- **The architecture is hybrid**: an LLM handles higher-level reasoning and adaptive strategy selection, while rule-based frameworks and the SLM handle tactical decisions (e.g., model selection, hyperparameter suggestions) for robustness and efficiency
- Five interconnected layers, each managed by specialized intelligent agents with clearly defined roles and interfaces (section 3.2) which are used to analyze the data submitted:
  - Intelligence layer (LLM orchestration):
    - reason about workflow state, choose the right tools, and adapt strategies
  - Perception layer:
    - Includes the Perception Agent, which is responsible for reading and processing the datasets
  - Preprocessing layer:
    - Managed by a Preprocessing Agent, which automatically builds data preprocessing pipelines based on schema discovery and a tool decider
  - Analytics layer
  - Optimization layer