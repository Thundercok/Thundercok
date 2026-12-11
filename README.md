# Huy Huỳnh

Computer Science undergraduate at Ton Duc Thang University.

I work on **machine learning and intelligent systems**. The recurring question behind my projects is how systems learn to reason, make decisions, and recognize when their own outputs should not be trusted.

My work spans experimental language-model research, reinforcement-learning-guided optimization, document intelligence, and local-first software. I care about measurable results, reproducible experiments, honest baselines, and clear boundaries between demonstrated findings and open hypotheses.

**Research direction:** Machine Learning · Learning & Intelligence  
**Initial deep specialization:** Reinforcement Learning  
**Broader interests:** reasoning, planning, representation learning, adaptive agents, and learning theory.

[Portfolio](https://thundercok.github.io) · [GitHub](https://github.com/Thundercok)

---

## Research

These projects investigate different parts of the same problem: how intelligent systems represent information, use it, and make decisions under constraints.

### [Structured Multi-Step Reasoning](https://github.com/Thundercok/structured-multi-step-reasoning)
*Counterfactual evaluation · Language-model reasoning · State-centric models*

Studies whether language models causally use the intermediate steps they generate. The work includes counterfactual interventions, controlled fine-tuning experiments, preregistered analyses, and replication attempts. The initial H1–H7 study has been submitted; the separate SLSC state-centric research has completed its first two phases, with GRPO planned as the next phase. Results are mixed: some effects replicate, others do not. The repository documents both.

### [Verified Document Intake](https://github.com/Thundercok/verified-document-intake)
*On-device OCR · Selective prediction · Evidence verification*

A privacy-preserving document-intake library for extracting structured fields from PDFs and scans. It studies field-level uncertainty, cross-engine agreement, deterministic checks, and selective abstention. Real-document evaluations show why agreement and format checks alone cannot guarantee correctness; several tested versions failed preregistered criteria or missed coverage targets.

### [VRPTW Neural Hybrid Optimizer](https://github.com/Thundercok/vrptw-neural-hybrid-optimizer)
*Deep reinforcement learning · ALNS · Operations research*

A hybrid Dueling DDQN and Adaptive Large Neighborhood Search solver with graph-based guidance and MILP set partitioning for the Vehicle Routing Problem with Time Windows. The revised evaluation uses equal wall-clock budgets. At the primary 300-second budget, the proposed configuration did not show a detectable fleet-size difference from the three comparators. Earlier fixed-iteration claims were withdrawn. The repository is archived; its manuscript and evidence records remain available.

---

## Systems & Engineering

### [Agent P / RAT](https://github.com/Thundercok/agent-p)
*Local-first AI · Document intelligence · Agent orchestration*

A local-first assistant and workbench spanning a native macOS app, a traditional terminal workspace, and a browser-based desk. It combines document search, provider adapters, multi-agent execution, isolated worktrees, verification, quota telemetry, and chat-health tools. The design emphasizes explicit trust boundaries and inspectable outcomes rather than treating model output as inherently reliable.

### [Physical Engineering's Last Exam Harness](https://github.com/Thundercok/wip-agent-harness)
*Agent evaluation · Benchmark infrastructure · Provider integration*

An experimental harness for the Google Research PLE benchmark. Current work focuses on provider integration, reliable task execution, and evaluation fidelity; the repository does not claim competitive benchmark performance.

### [Claude Terminal](https://github.com/Thundercok/claude-terminal)
*Terminal workflows · CLI tooling*

A focused terminal interface for working with Claude-related sessions and quota workflows.

### [AIO Messenger CLI](https://github.com/Thundercok/aio-messenger-cli)
*Messaging infrastructure · Terminal clients*

A terminal-oriented messaging client and integration project built around Matrix/Synapse and related bridges.

---

## Other Projects

**[Beauty AI Consultant](https://github.com/Thundercok/beauty-ai-consultant)** · *Completed*  
A browser-local beauty application for skin-tone analysis, virtual makeup try-on, color science, and cosmetic discovery.

**[Multimodal Intent Inference — GestureFlow](https://github.com/Thundercok/multimodal-intent-inference)** · *Completed prototype*  
A native macOS hands-free interaction prototype using Apple Vision hand tracking, deterministic gesture arbitration, and experimental desktop-context fusion.

**[Archetype Symbolic Reasoning](https://github.com/Thundercok/archetype-symbolic-reasoning)** · *Exploratory*  
A deterministic neuro-symbolic toolkit for formal systems including I Ching, Tarot, and Lenormand, with structured state transitions, constraint checks, and canonical grounding.

**[Generalist Gaming Agent](https://github.com/Thundercok/generalist-gaming-agent)** · *Paused*  
Research notes and archived experiments for offline browser-game agents.

**[Kirkification OMDP](https://github.com/Thundercok/kirkification-omdp)** · *Exploratory*  
An experimental pipeline studying whether controlled meme-derived facial distortions can affect morphology measurements in latent diffusion models. The proposed data-pollution mechanism remains a hypothesis, not an established finding.

---

I am interested in learning mechanisms, reasoning, reinforcement learning, and building adaptive intelligent systems.

[Portfolio and contact](https://thundercok.github.io)
