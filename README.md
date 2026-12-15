# Huy Huỳnh

I practice Computer Black Magic and write scriptures.

[Portfolio](https://thundercok.github.io)

---

## Currently building

### [Agent-P](https://github.com/Thundercok/agent-p)
*Local-first assistant · Agent orchestration · Developer tooling*

A local-first AI assistant and workbench, evolved from the project formerly called RAT. It is built as three coordinated layers:

- **Agent-P Desk (v1.0.0)** — a React 19 / TypeScript / Express browser workbench for multi-agent coding races, verified diffs, guarded undo, execution traces, and modular document, notes, En–Vi translation, and quiz tools.
- **Python orchestrator (`agent_p_core`)** — runs agents in isolated Git worktrees, coordinates parallel attempts, verifies results, and tracks provider quotas and runtime vitals. It also works as an interactive terminal shell.
- **Native macOS app and CLI** — a PyQt6 / Qt Quick assistant with global hotkeys, local hybrid document search, MLX/Ollama Q&A, offline translation, and an MCP server.

The system is local-first, with cloud model routes available when configured. Its `p job` command can run long-lived shell commands detached from the chat; jobs continue if Agent-P closes and report their results when it opens again.

**Current focus:** tighten the boundaries between the desk, orchestration core, and local knowledge tools while improving routing, health reporting, and reliable execution.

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

### [Structured Multi-Step Reasoning](https://github.com/Thundercok/structured-multi-step-reasoning) · *Archived*
*LLM reasoning · Counterfactual evaluation*

A research project studying whether models causally use the intermediate reasoning steps they produce (H1–H7). The EACL 2027 SRW manuscript is frozen; a Knowledge-Based Systems manuscript has been submitted. Results vary across replications and numerical precision.

The repository keeps preregistrations, audit records, negative results, and limitations alongside the positive findings.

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
*Terminal applications · Direct Messenger connector · Rust · Matrix*

A keyboard-driven terminal messaging client. Its new direct mode connects the TUI to a standalone Messenger connector over a local JSON-lines protocol, without Matrix or Synapse. Group chats support conversation listing, paged history, live messages, and text sending; end-to-end encrypted 1:1 chats remain read-only through the web gateway. The legacy Matrix-based path is retained.

**Current focus:** validate the connector against a real Messenger account and measure reliability; current testing has been offline only.

### [TempoTec V1 Multitool](https://github.com/Thundercok/tempotec-v1-multitool)
*Embedded Linux · Firmware reverse engineering · C · ESP32*

Turning a TempoTec Variations V1 music player into a pocket research tool. I have obtained root access, backed up the device's NAND partitions, and built and flashed a replacement C music player.

The hardware expansion is not complete yet. but i will occasionally come back to work on it for my own gains, don't expect much.

---

I am interested in learning mechanisms, reasoning, reinforcement learning, local-first systems, and the engineering of reliable AI tools.

[Portfolio and contact](https://thundercok.github.io)
