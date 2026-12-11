# Huy Huỳnh

I practice Computer Black Magic.

Computer Science student building local-first software, agent infrastructure, and research prototypes. I like systems that can be inspected, experiments that can be falsified, and documentation that says what actually happened — including when something did not work.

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

### [Physical Engineering's Last Exam — Harness](https://github.com/Thundercok/wip-agent-harness)
*Agent evaluation · Benchmark infrastructure · Provider integration*

An experimental harness for the Google Research PLE benchmark. The active track lives in `pe_last_exam/`; the workspace also preserves older harness and competition experiments.

**Current direction:** reliable provider integration, reproducible task execution, and evaluation fidelity. A working scaffold is not the same thing as a competitive benchmark result.

### [TempoTec V1 Multitool](https://github.com/Thundercok/tempotec-v1-multitool)
*Embedded Linux · Firmware reverse engineering · C · ESP32*

Turning a TempoTec Variations V1 music player into a pocket research tool. I have obtained root access, backed up the device's NAND partitions, and built and flashed a replacement C music player.

**Current direction:** establish the V1-to-ESP32-S3 link, build the external hardware, and bring up the radio-tool interface. The hardware expansion is not complete yet.

---

## Research & engineering

### [Structured Multi-Step Reasoning](https://github.com/Thundercok/structured-multi-step-reasoning)
*LLM reasoning · Counterfactual evaluation · State-centric models · RL*

Two connected research tracks:

- **Counterfactual step-dependence (H1–H7):** studies whether models causally use the intermediate reasoning steps they produce. The EACL 2027 SRW manuscript is frozen; a Knowledge-Based Systems manuscript has been submitted. Results vary across replications and numerical precision.
- **State-centric reasoning (SLSC):** deterministic state verification, verifier-guided SFT, and GRPO/DAPO experiments on theory-of-mind conversations. Phases 1–3b are complete; broader generalization and OOD evaluation remain.

The repository keeps preregistrations, audit records, negative results, and limitations alongside the positive findings.

### [Verified Document Intake](https://github.com/Thundercok/verified-document-intake)
*Document AI · OCR · Selective prediction · Evidence verification*

An on-device document-intake project focused on field-level uncertainty, provenance, cross-engine verification, and knowing when to abstain. Real-document evaluations have exposed substantial reliability gaps; this is research software, not a certified production system.

### [Archetype Symbolic Reasoning](https://github.com/Thundercok/archetype-symbolic-reasoning)
*Neuro-symbolic systems · Deterministic computation · MCP*

A standalone toolkit for representing selected symbolic systems with explicit state transitions, structural constraints, and canonical grounding. The implemented scope includes I Ching, Tarot, and Lenormand; additional systems remain planned.

---

## Built, completed, or archived

### [VRPTW Neural Hybrid Optimizer](https://github.com/Thundercok/vrptw-neural-hybrid-optimizer) · *Archived*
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

## Backlog / things I want to return to

These are intentions, not claims that the work is already implemented.

- **Agent-P decomposition:** separate genuinely reusable orchestration and local-knowledge capabilities from the desktop product without splitting the codebase prematurely.
- **Conversation health evaluator:** build a lightweight evaluator that can tell when a long LLM session is losing coherence, and help move to a fresh session without losing useful context.
- **Attention-friendly reader:** prototype a reader that makes long-form material easier to stay with, rather than merely summarizing everything into disconnected snippets.
- **TempoTec hardware expansion:** finish the ESP32-S3 coprocessor, transport, and radio-facing UI.
- **SLSC generalization:** run the planned Phase 4 OOD and cross-benchmark stress tests.
- **PLE evaluation:** keep improving provider reliability and benchmark fidelity before making performance claims.

---

I am interested in learning mechanisms, reasoning, reinforcement learning, local-first systems, and the engineering of reliable AI tools.

[Portfolio and contact](https://thundercok.github.io)
