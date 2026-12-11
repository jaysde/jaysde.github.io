# Reinforcement Learning: A Research Roadmap From the Fundamentals to Modern AI

*An introduction to reinforcement learning, its evolution, landmark research papers, and a structured reading path for anyone who wants to understand the field from the ground up.*

## Introduction

Reinforcement Learning (RL) is one of the fundamental areas of artificial intelligence. It studies how an intelligent agent can learn to make decisions by interacting with an environment, observing the consequences of its actions, and improving its behavior through experience.

Unlike supervised learning, where a model learns from labeled examples, reinforcement learning does not necessarily receive the correct answer for every situation. Instead, it learns through interaction and feedback.

Consider a robot learning to walk. Nobody needs to explicitly program every movement of its legs. The robot can attempt different movements, observe whether it maintains balance or falls, receive feedback, and gradually discover better ways to move.

The same underlying idea can be applied to playing games, controlling autonomous vehicles, optimizing industrial processes, training robotic systems, and improving the reasoning capabilities of large language models.

However, understanding reinforcement learning is not simply about learning algorithms such as Q-Learning, DQN, PPO, or SAC. Each algorithm emerged from a particular research problem, and many modern developments build upon decades of earlier work.

For someone entering the field, the real challenge is knowing where to begin, which papers matter, how different research directions connect, and how to follow the development of an idea over time.

This guide provides a structured path through that research landscape.

---

## 1. Understanding the foundations of reinforcement learning

Before exploring modern research, it is important to understand the mathematical problem that reinforcement learning attempts to solve.

Most classical reinforcement learning problems are formulated as Markov Decision Processes (MDPs).

An MDP consists of five fundamental elements:

- **Agent:** The system that makes decisions.
- **Environment:** The world in which the agent operates.
- **State:** The information describing the current situation.
- **Action:** A decision made by the agent.
- **Reward:** Feedback indicating the immediate desirability of an outcome.

The agent observes a state, chooses an action, receives a reward, and transitions into another state.

The objective is not necessarily to maximize the immediate reward. Instead, the agent attempts to maximize its expected cumulative reward over time.

This introduces several important concepts:

**Policy:** A strategy that determines which action an agent should take in a given state.

**Value function:** An estimate of the expected future reward associated with a state.

**Action-value function:** An estimate of the expected future reward associated with taking a particular action in a particular state.

**Exploration and exploitation:** The balance between trying unfamiliar actions and using actions that have already demonstrated good results.

**Bellman equation:** A mathematical relationship that expresses the value of a state in terms of its immediate reward and future expected value.

These concepts form the foundation of almost every major reinforcement learning algorithm.

### Where to start

The best starting point is *Reinforcement Learning: An Introduction*, Second Edition, by Richard Sutton and Andrew Barto.

[Read the book online for free](http://incompleteideas.net/book/the-book-2nd.html).

It provides a systematic introduction to the mathematical foundations, value functions, dynamic programming, Monte Carlo methods, temporal-difference learning, and policy optimization.

Do not rush through this material. Understanding these ideas will make later research papers considerably easier to follow.

---

## 2. The evolution of reinforcement learning

Reinforcement learning did not emerge as a single algorithm. It developed through several research directions, each attempting to address limitations in previous approaches.

Understanding this evolution helps explain why modern algorithms are designed the way they are.

### Era 1: Mathematical foundations and dynamic programming (1950–1987)

The early development of reinforcement learning was closely connected to dynamic programming, optimal control, decision theory, and mathematical optimization.

Researchers were interested in understanding how an agent could make a sequence of decisions while maximizing its long-term outcomes.

Richard Bellman's work on dynamic programming established mathematical principles that later became central to reinforcement learning.

Markov Decision Processes provided a framework for representing sequential decision-making under uncertainty.

An important early contribution was:

- [Dynamic Programming and Markov Processes — Richard Bellman, 1960](https://books.google.com/books?q=Dynamic+Programming+and+Markov+Processes+Bellman)

The period established the mathematical language required to formulate and solve sequential decision-making problems.

**What to understand:** Dynamic programming, MDPs, Bellman equations, value iteration, policy iteration, and optimal control.

### Era 2: Classical reinforcement learning (1988–2005)

The next major development was learning directly from experience rather than relying entirely on a known mathematical model of the environment.

Temporal-Difference Learning became an important development because it allowed an agent to update its predictions using successive estimates rather than waiting for the final outcome of an entire sequence.

This was followed by algorithms such as Q-Learning and SARSA, which allowed agents to learn action values through interaction.

Important research papers include:

1. [Learning to Predict by the Methods of Temporal Differences — Richard Sutton, 1988](https://doi.org/10.1007/BF00115009)
2. [Q-Learning — Christopher Watkins and Peter Dayan, 1992](https://doi.org/10.1007/BF00992698)
3. [Simple Statistical Gradient-Following Algorithms for Connectionist Reinforcement Learning — Ronald Williams, 1992](https://doi.org/10.1007/BF00992696)
4. [Policy Gradient Methods for Reinforcement Learning with Function Approximation — Sutton et al., 2000](https://papers.nips.cc/paper_files/paper/1999/hash/464d828b85b0bed98e80ade0a5c43b0f-Abstract.html)

These contributions established many of the fundamental approaches used in reinforcement learning today.

**What to understand:** Monte Carlo learning, TD learning, Q-Learning, SARSA, policy gradients, and actor–critic architectures.

### Era 3: Deep reinforcement learning (2013–2018)

Classical reinforcement learning worked well for relatively small and manageable state spaces. However, real-world problems often involve enormous amounts of information.

Consider an agent playing a video game. Its input might consist of thousands of pixels rather than a small set of predefined states.

Deep learning provided a way to learn useful representations directly from complex observations.

A major milestone came from DeepMind's Deep Q-Network (DQN), which combined deep neural networks with Q-Learning.

The resulting system learned to play Atari games directly from screen pixels.

Important research papers:

1. [Playing Atari with Deep Reinforcement Learning — 2013](https://arxiv.org/abs/1312.5602)
2. [Human-Level Control Through Deep Reinforcement Learning — 2015](https://doi.org/10.1038/nature14236)
3. [Continuous Control with Deep Reinforcement Learning — 2015](https://arxiv.org/abs/1509.02971)
4. [Trust Region Policy Optimization — 2015](https://arxiv.org/abs/1502.05477)
5. [Asynchronous Methods for Deep Reinforcement Learning — 2016](https://arxiv.org/abs/1602.01783)
6. [Proximal Policy Optimization Algorithms — 2017](https://arxiv.org/abs/1707.06347)
7. [Soft Actor-Critic — 2018](https://arxiv.org/abs/1801.01290)

This period introduced several influential algorithm families, including DQN, DDPG, A3C, TRPO, PPO, and SAC.

**What to understand:** Neural function approximation, experience replay, target networks, policy optimization, actor–critic methods, and continuous control.

### Era 4: Planning, search, and self-play (2016–2021)

Another important research direction explored whether agents could improve their decision-making through planning and simulated experience.

AlphaGo demonstrated that deep neural networks combined with reinforcement learning and tree search could achieve extraordinary performance in Go.

AlphaGo Zero took this further by learning through self-play without relying on human game demonstrations.

AlphaZero extended the approach to chess, shogi, and Go.

MuZero introduced another important idea: an agent could learn an internal model useful for planning without being given the complete rules of the environment.

Important research papers:

1. [Mastering the Game of Go with Deep Neural Networks and Tree Search — 2016](https://doi.org/10.1038/nature16961)
2. [Mastering the Game of Go without Human Knowledge — 2017](https://doi.org/10.1038/nature24270)
3. [Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm — 2017](https://arxiv.org/abs/1712.01815)
4. [Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model — MuZero, 2019](https://arxiv.org/abs/1911.08265)

This research connected reinforcement learning with search, planning, strategic reasoning, and self-improvement.

**What to understand:** Monte Carlo Tree Search, self-play, model-based planning, learned dynamics, and search-based decision-making.

### Era 5: World models and model-based reinforcement learning (2018–present)

One of the most interesting directions in modern reinforcement learning is the development of world models.

A world model is an internal representation that allows an agent to predict how its environment may evolve.

Instead of learning only which action produces a desirable reward, an agent can learn how the environment changes in response to different actions.

It can then use this knowledge to imagine possible future situations and plan accordingly.

This is an important conceptual shift.

An agent does not have to rely exclusively on repeatedly interacting with the real environment. It can also learn from predictions generated by its internal model.

Important research papers:

1. [World Models — 2018](https://arxiv.org/abs/1803.10122)
2. [Learning Latent Dynamics for Planning from Pixels — PlaNet, 2018](https://arxiv.org/abs/1811.04551)
3. [Dream to Control: Learning Behaviors by Latent Imagination — Dreamer, 2019](https://arxiv.org/abs/1912.01603)
4. [Mastering Atari with Discrete World Models — DreamerV2, 2020](https://arxiv.org/abs/2010.02193)
5. [Mastering Diverse Domains through World Models — DreamerV3, 2023](https://arxiv.org/abs/2301.04104)
6. [TD-MPC2: Scalable, Robust World Models for Continuous Control — 2023](https://arxiv.org/abs/2310.16828)

This direction is particularly relevant to research involving planning, spatial understanding, prediction, and general-purpose intelligence.

**What to understand:** Latent representations, environment dynamics, predictive models, model predictive control, imagination-based learning, and planning.

---

## 3. Important research branches beyond the main timeline

The evolution described above is not a single linear progression. Several research communities developed in parallel, addressing different challenges.

Once the foundations are clear, it is useful to explore these branches independently.

### A. Exploration and intrinsic motivation

One of the central challenges in reinforcement learning is discovering useful behavior when rewards are sparse or difficult to obtain.

How can an agent learn something meaningful when it rarely receives positive feedback?

Research in exploration and intrinsic motivation investigates how agents can develop curiosity, discover unfamiliar states, and learn useful behaviors without relying entirely on externally provided rewards.

Start with:

- [Unifying Count-Based Exploration and Intrinsic Motivation — 2016](https://arxiv.org/abs/1606.01868)
- [Curiosity-Driven Exploration by Self-Supervised Prediction — 2017](https://arxiv.org/abs/1705.05363)
- [Hindsight Experience Replay — 2017](https://arxiv.org/abs/1707.01495)
- [Exploration by Random Network Distillation — 2018](https://arxiv.org/abs/1810.12894)

### B. Generalization and transfer learning

An agent that performs well in its training environment is not necessarily capable of handling unfamiliar situations.

This raises an important question: Can reinforcement learning systems develop knowledge that transfers to new environments and tasks?

Research in this area investigates transferable representations, zero-shot generalization, goal-conditioned learning, and reusable skills.

Start with:

- [Universal Value Function Approximators — 2015](https://proceedings.mlr.press/v37/schaul15.html)
- [Successor Features for Transfer in Reinforcement Learning — 2016](https://arxiv.org/abs/1606.05312)
- [Quantifying Generalization in Reinforcement Learning — 2019](https://arxiv.org/abs/1812.02341)
- [Benchmarking Zero-Shot Generalization in Deep Reinforcement Learning — 2019](https://arxiv.org/abs/1912.01588)

### C. Offline reinforcement learning

Traditional reinforcement learning usually involves interacting with an environment to collect experience.

However, real-world interaction can be expensive, time-consuming, or impractical.

Offline reinforcement learning attempts to learn decision-making policies from previously collected datasets without requiring additional online interaction during training.

This is particularly interesting for robotics, autonomous systems, and other environments where collecting new experiences can be difficult.

Start with:

- [Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems — 2020](https://arxiv.org/abs/2005.01643)
- [Conservative Q-Learning for Offline Reinforcement Learning — 2020](https://arxiv.org/abs/2006.04779)
- [Offline Reinforcement Learning with Implicit Q-Learning — 2021](https://arxiv.org/abs/2110.06169)

### D. Imitation learning and inverse reinforcement learning

Not every agent needs to discover every behavior independently.

Sometimes, it is possible to learn from demonstrations provided by humans or other intelligent agents.

Imitation learning investigates how an agent can reproduce demonstrated behavior.

Inverse reinforcement learning takes this further by attempting to infer the underlying reward function or objectives that explain an expert's behavior.

Start with:

- [Algorithms for Inverse Reinforcement Learning — 2000](https://ai.stanford.edu/~ang/papers/icml00-irl.pdf)
- [Apprenticeship Learning via Inverse Reinforcement Learning — 2004](https://ai.stanford.edu/~ang/papers/icml04-apprentice.pdf)
- [Generative Adversarial Imitation Learning — 2016](https://arxiv.org/abs/1606.03476)

### E. Multi-agent reinforcement learning

What happens when multiple agents interact with one another?

They may cooperate, compete, negotiate, communicate, or develop strategies that emerge from repeated interaction.

Multi-agent reinforcement learning investigates these problems.

Start with:

- [Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments — 2017](https://arxiv.org/abs/1706.02275)
- [QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning — 2018](https://arxiv.org/abs/1803.11485)
- [Emergent Tool Use from Multi-Agent Autocurricula — 2019](https://arxiv.org/abs/1909.07528)

### F. Robotics and embodied intelligence

Reinforcement learning also provides a framework for learning physical behaviors.

Robots can learn locomotion, grasping, object manipulation, navigation, and other tasks through interaction with simulated or real environments.

This research connects reinforcement learning with computer vision, perception, control theory, and physical simulation.

Start with:

- [End-to-End Training of Deep Visuomotor Policies — 2015](https://arxiv.org/abs/1504.00702)
- [QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation — 2018](https://arxiv.org/abs/1806.10293)
- [Learning Dexterous In-Hand Manipulation — 2018](https://arxiv.org/abs/1808.00177)
- [A Generalist Agent — Gato, 2022](https://arxiv.org/abs/2205.06175)
- [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control — 2023](https://arxiv.org/abs/2307.15818)

---

## 4. The intersection of reinforcement learning and large language models

More recently, reinforcement learning has become an important part of research into large language models and reasoning systems.

Language models are initially trained through large-scale next-token prediction. However, pretraining alone does not necessarily produce the desired behavior for instruction following, problem-solving, or multi-step reasoning.

Researchers have therefore investigated different post-training methods that use human preferences, AI feedback, reward models, and verifiable outcomes.

This has created several important research directions.

### Reinforcement Learning from Human Feedback

RLHF uses human preferences to guide model behavior.

Instead of manually defining every desirable response, researchers can collect comparisons between model outputs, train a reward model, and optimize the language model to produce preferred responses.

An important early paper is:

[Deep Reinforcement Learning from Human Preferences — 2017](https://arxiv.org/abs/1706.03741)

This was followed by:

[Training Language Models to Follow Instructions with Human Feedback — InstructGPT, 2022](https://arxiv.org/abs/2203.02155)

### Direct Preference Optimization

Direct Preference Optimization (DPO) introduced a different approach to preference-based language model training.

It avoids the conventional separate reward-model-plus-RL optimization pipeline by directly optimizing a preference objective.

[Direct Preference Optimization: Your Language Model Is Secretly a Reward Model — 2023](https://arxiv.org/abs/2305.18290)

DPO is related to the broader preference-learning family, but it is not itself a conventional reinforcement learning algorithm.

### Reinforcement learning for reasoning

An increasingly interesting direction is using reinforcement learning to improve mathematical reasoning, coding, and other tasks where outputs can be evaluated against verifiable results.

Some important research milestones include:

1. [Training Verifiers to Solve Math Word Problems — 2021](https://arxiv.org/abs/2110.14168)
2. [Let's Verify Step by Step — 2023](https://arxiv.org/abs/2305.20050)
3. [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models — 2024](https://arxiv.org/abs/2402.03300)
4. [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning — 2025](https://arxiv.org/abs/2501.12948)

DeepSeekMath introduced Group Relative Policy Optimization (GRPO), an approach that became particularly relevant to subsequent reasoning-model research.

This area connects reinforcement learning with language modeling, search, verification, optimization, and multi-step problem-solving.

---

## 5. Where should a beginner actually start?

One of the biggest mistakes when entering a research field is attempting to read every important paper immediately.

Reinforcement learning has decades of research behind it. A modern paper may cite dozens of earlier works, and those works may introduce entirely different research directions.

Reading every cited paper is neither necessary nor efficient.

Instead, follow a structured reading process.

### Step 1: Understand the mathematical foundations

Start with Sutton and Barto's textbook.

Focus on:

- Markov Decision Processes
- Bellman equations
- Dynamic programming
- Monte Carlo methods
- Temporal-Difference Learning
- SARSA and Q-Learning
- Policy gradients

Your goal is to understand the problem formulations and the ideas behind the algorithms, not just memorize their names.

### Step 2: Read a survey paper

Once you understand the fundamentals, find a survey paper covering the particular area you want to explore.

Surveys are especially useful because they organize existing research into categories, explain the development of different approaches, compare algorithms, and identify unresolved problems.

Instead of starting with 50 individual papers, a survey can give you a conceptual map of the field.

Some useful surveys include:

| Research area | Survey or review |
|---|---|
| Classical RL | [Reinforcement Learning: A Survey (1996)](https://doi.org/10.1613/jair.301) |
| Deep RL | [Deep Reinforcement Learning: A Brief Survey (2017)](https://doi.org/10.1109/MSP.2017.2743240) |
| Deep RL, broader review | [Deep Reinforcement Learning: A Survey (2024)](https://doi.org/10.1109/TNNLS.2022.3207346) |
| Model-based RL | [Model-Based Reinforcement Learning: A Survey (2023)](https://doi.org/10.1561/2200000086) |
| Offline RL | [A Survey on Offline Reinforcement Learning (2024)](https://doi.org/10.1109/TNNLS.2023.3250269) |
| RL for reasoning models | [A Survey of Reinforcement Learning for Large Reasoning Models (2025)](https://arxiv.org/abs/2509.08827) |

### Step 3: Identify the landmark papers

After reading a survey, identify the most influential papers in the particular research direction.

Start with the papers that introduced major ideas or established widely used approaches.

For example, if you are studying deep reinforcement learning, a reasonable sequence would be:

DQN → TRPO → A3C → PPO → SAC.

If you are studying world models:

World Models → PlaNet → Dreamer → DreamerV2 → DreamerV3.

If you are studying reinforcement learning for reasoning:

RLHF → InstructGPT → DPO → DeepSeekMath → DeepSeek-R1.

This gives you a historical and conceptual progression rather than an unrelated collection of papers.

### Step 4: Follow the citation trail

Once you have identified an important paper, investigate its references and subsequent research.

There are two directions to follow:

**Backward citation tracing:** Look at the references cited by the paper. This helps identify the foundational work and the research problems that motivated it.

**Forward citation tracing:** Find newer papers that cite the original paper. This helps you understand how the original idea developed, how researchers improved it, and what limitations they discovered.

Useful research discovery tools include:

- [Google Scholar](https://scholar.google.com/) — Find papers and explore their citation counts.
- [Semantic Scholar](https://www.semanticscholar.org/) — Discover related papers and citation relationships.
- [Connected Papers](https://www.connectedpapers.com/) — Explore visual graphs of related research.
- [ResearchRabbit](https://www.researchrabbit.ai/) — Build and explore collections of related papers.
- [OpenAlex](https://openalex.org/) — Explore scholarly works, authors, and citation relationships.

You do not need to read every paper in a citation graph. Read the papers that explain a concept, method, or limitation that is important to your understanding.

### Step 5: Understand what changed between papers

When reading two papers from the same research lineage, ask:

1. What problem did the earlier paper attempt to solve?
2. What limitation remained?
3. What new idea did the next paper introduce?
4. What assumptions did the new approach make?
5. How did the experiments demonstrate an improvement?
6. What limitations remain unresolved?

These questions help transform paper reading into actual research understanding.

---

## 6. A practical research roadmap

A structured study plan can make the process considerably easier.

Here is one possible six-month learning path.

| Period | Research focus | Practical objective |
|---|---|---|
| Month 1 | Mathematical foundations and classical RL | Implement bandits, SARSA, and Q-Learning |
| Month 2 | Deep reinforcement learning | Implement DQN and PPO |
| Month 3 | Policy optimization and planning | Experiment with SAC and Monte Carlo Tree Search |
| Month 4 | Model-based RL and world models | Explore latent dynamics and Dreamer-style approaches |
| Month 5 | Exploration, generalization, and offline RL | Study curiosity, transfer learning, and Decision Transformers |
| Month 6 | Foundation models and reasoning | Understand RLHF, GRPO, and reasoning-model training |

You do not have to master every research branch within six months. The purpose is to establish a strong foundation and identify the areas that deserve deeper investigation.

### Recommended learning resources

**Books**

- [Reinforcement Learning: An Introduction — Sutton and Barto](http://incompleteideas.net/book/the-book-2nd.html)
- [Algorithms for Reinforcement Learning — Csaba Szepesvári](https://sites.ualberta.ca/~szepesva/rlbook.html)

**University courses**

- [David Silver's Reinforcement Learning Course](https://www.davidsilver.uk/teaching/)
- [UC Berkeley CS285: Deep Reinforcement Learning](https://rail.eecs.berkeley.edu/deeprlcourse/)
- [Stanford CS234: Reinforcement Learning](https://web.stanford.edu/class/cs234/)

**Practical resources**

- [OpenAI Spinning Up](https://spinningup.openai.com/)
- [Hugging Face Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course/unit0/introduction)

---

## 7. Choosing a research direction

After understanding the foundations, it becomes easier to identify which part of reinforcement learning deserves deeper investigation.

Some major research directions include:

**World models:** How can an agent learn an internal representation of its environment and predict future outcomes?

**Planning and reasoning:** How can an agent evaluate possible actions, plan over long horizons, and solve complex problems?

**Generalization and transfer learning:** How can an agent apply knowledge acquired in one environment to unfamiliar environments and tasks?

**Exploration and intrinsic motivation:** How can an agent discover useful information and develop new behaviors without relying entirely on external rewards?

**Hierarchical reinforcement learning:** How can complex behavior be decomposed into reusable skills and higher-level decisions?

**Continual reinforcement learning:** How can an agent continue learning over time without losing previously acquired capabilities?

**Embodied intelligence:** How can an agent connect perception, spatial understanding, planning, and physical interaction?

**Reinforcement learning for foundation models:** How can interaction, feedback, and reward optimization improve the capabilities of large language and multimodal models?

These are not isolated areas. Many important research questions exist at their intersections.

For example, combining world models with planning and generalization could help develop agents that learn more efficiently, predict unfamiliar situations, and transfer knowledge across different environments.

Similarly, combining reinforcement learning with foundation models and embodied intelligence could enable systems to connect abstract reasoning with real-world actions.

---

## Conclusion

Reinforcement learning is much more than a collection of algorithms. It is a broad research discipline concerned with how intelligent systems learn to make decisions, improve through experience, and operate in uncertain environments.

Its development spans mathematical foundations, classical learning algorithms, deep neural networks, planning, self-play, world models, robotics, and modern foundation models.

For anyone entering the field, the most effective approach is to build understanding progressively:

**Learn the mathematics → Understand classical RL → Study deep RL → Explore planning and world models → Investigate generalization and embodied intelligence → Study reinforcement learning in foundation models.**

Most importantly, do not approach research as a checklist of papers to finish.

Approach it as a connected body of knowledge. Understand why a particular paper was written, which problem it addressed, what ideas it introduced, and how subsequent research built upon those ideas.

That is how you move from simply reading reinforcement learning papers to understanding the research landscape and eventually identifying questions worth investigating yourself.

*The field continues to evolve, and this roadmap is intended as a starting point rather than an exhaustive or definitive bibliography.*
