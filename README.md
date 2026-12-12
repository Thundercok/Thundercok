# Huy Huỳnh

I practice Computer Black Magic and write scriptures.

[Portfolio](https://thundercok.github.io)

---

## Currently building

### [Agent-P](https://github.com/Thundercok/agent-p)
*Local-first assistant · Agent orchestration · Developer tooling*

A personal AI assistant and workbench, evolved from the project formerly called RAT. It brings together a native macOS app, a terminal workspace, and a browser-based desk.

- Multi-agent execution in isolated Git worktrees, with verification and inspectable diffs.
- Local document search and Q&A, translation, notes, and study tools.
- Provider adapters, quota and runtime telemetry, CLI, and MCP integration.

**Current direction:** make the boundaries between the assistant, orchestration core, and local knowledge tools cleaner; improve local-first routing and health reporting; decide what deserves to become an independent package.

### [Page Finder](https://github.com/Thundercok/page-finder)
*Python · PDF retrieval · Information access*

A lightweight Python package for finding where a PDF discusses an idea. Combines exact lexical page search with question-to-page ranking, including optional model-assisted keyword expansion for cross-language queries. Built as a standalone retrieval component, not an OCR or question-answering system.

### [Physical Engineering's Last Exam — Harness](https://github.com/Thundercok/wip-agent-harness)
*Agent evaluation · Benchmark infrastructure · Provider integration*

An experimental harness for the Google Research PLE benchmark. The active track lives in `pe_last_exam/`; the workspace also preserves older harness and competition experiments.

**Current direction:** reliable provider integration, reproducible task execution, and evaluation fidelity. A working scaffold is not the same thing as a competitive benchmark result.

---

## Research & engineering

### [Verified Document Intake](https://github.com/Thundercok/verified-document-intake)
*Document AI · OCR · Selective prediction · Evidence verification*

A local research workbench for selectively verifying Vietnamese administrative documents. It combines deterministic field-level checks with corpus exploration and OCR/gate audit reporting to examine when extracted values should be accepted or rejected. Real-scan evaluations have exposed reliability and coverage gaps; this is research software, not an end-to-end OCR pipeline or a production document-processing service.

### [Archetype Symbolic Reasoning](https://github.com/Thundercok/archetype-symbolic-reasoning)
*Neuro-symbolic systems · Deterministic computation · MCP*

A standalone toolkit for representing selected symbolic systems with explicit state transitions, structural constraints, and canonical grounding. The implemented scope includes I Ching, Tarot, and Lenormand; additional systems remain planned.

### [State-Centric Reasoning](https://github.com/Thundercok/state-centric-reasoning)
*LLM reasoning · Explicit state transitions · Verifier-guided training*

Research into LLM reasoning as explicit, verifiable state transitions (SLSC / SCCR). Explores deterministic state checking and verifier-guided training, with experiments on theory-of-mind tasks. The repository preserves the research brief, roadmap, and experimental record; broader generalization remains an open question.

---

## Built, completed, archived, or backlogged


### [Structured Multi-Step Reasoning](https://github.com/Thundercok/structured-multi-step-reasoning)  *Archived*
*LLM reasoning · Counterfactual evaluation*

A research project studying whether models causally use the intermediate reasoning steps they produce (H1–H7). The EACL 2027 SRW manuscript is frozen; a Knowledge-Based Systems manuscript has been submitted. Results vary across replications and numerical precision.

The repository keeps preregistrations, audit records, negative results, and limitations alongside the positive findings.


### [VRPTW Neural Hybrid Optimizer](https://github.com/Thundercok/vrptw-neural-hybrid-optimizer) ·
*Operations research · Vehicle routing · DRL · ALNS*

A hybrid Dueling DDQN and Adaptive Large Neighborhood Search solver for the Vehicle Routing Problem with Time Windows, with graph-based guidance and MILP set partitioning. The revised equal-wall-clock evaluation did not establish a detectable fleet-size improvement over the comparators. Earlier fixed-iteration claims were withdrawn; the repository preserves the experiments and evidence.

### [Beauty AI Consultant](https://github.com/Thundercok/beauty-ai-consultant) · *Completed*
*Browser-local computer vision · Color science · React*

A privacy-first browser application for skin-tone analysis, virtual makeup try-on, and cosmetic color discovery. Image analysis runs locally in the browser.

### [GestureFlow — Multimodal Intent Inference](https://github.com/Thundercok/multimodal-intent-inference) · *Archived prototype*
*Computer vision · Apple Vision · Hands-free interaction*

A macOS prototype exploring hand-tracking gestures and desktop-context fusion for hands-free interaction.

### [AIO Messenger CLI](https://github.com/Thundercok/aio-messenger-cli)
*Terminal applications · Matrix · Messaging bridges*

A terminal-first messaging client built around a local Matrix/Synapse environment and a Meta bridge.

### [Commit Cat](https://github.com/Thundercok/commit-cat)
*Python · Git tooling*

A small tool for tracking progress toward a deliberately designed GitHub contribution-graph pattern using real, meaningful commits — never generated activity.

---

### [TempoTec V1 Multitool](https://github.com/Thundercok/tempotec-v1-multitool)
*Embedded Linux · Firmware reverse engineering · C · ESP32*

Turning a TempoTec Variations V1 music player into a pocket research tool. I have obtained root access, backed up the device's NAND partitions, and built and flashed a replacement C music player.

The hardware expansion is not complete yet. but i will occasionally come back to work on it for my own gains, don't expect much.

---

I am interested in learning mechanisms, reasoning, reinforcement learning, local-first systems, and the engineering of reliable AI tools.

[Portfolio and contact](https://thundercok.github.io)
