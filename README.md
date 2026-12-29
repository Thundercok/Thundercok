Portfolio: [thundercok.github.io](https://thundercok.github.io)

## Software & Tools

Each line says how far it has been checked: *works locally* (its tests pass on a computer), *on one device* (run on the author's hardware), or *in progress*.

- **[RAT — Recursive Agentic Tasking](https://github.com/Thundercok/recursive-agentic-tasking-harness)** · *works locally* — Local-first harness that sends prompts to agent CLIs (Claude Code, Antigravity, Ollama) by fixed rules, with a Thompson-sampling bandit learning in shadow mode. One-shot runs and races work in throwaway Git worktrees; a rule-based verifier checks agents' claims against their logs and diffs. Terminal shell and Web Desk.
- **[Agent-P](https://github.com/Thundercok/agent-p)** · *works locally* — PDF reader in the browser: local lexical search plus a 2.2 MB static-embedding model, page-grounded explanations, optional in-browser generation. OCR and the optional models download on first use.
- **[TempoTec V1 Multitool](https://github.com/Thundercok/tempotec-v1-multitool)** · *alpha, on one device* — Native C music player and pocket Linux toolkit that replaces the stock system of the TempoTec Variations V1. Several features are tested on a computer only; the README lists which.
- **[Discreet Messenger](https://github.com/Thundercok/discrete-messenger)** · *in progress* — Local-first Facebook Messenger client: Rust TUI and a 127.0.0.1 web UI. Encrypted chats are implemented and unit-tested; real-account verification is in progress. Successor of [AIO Messenger CLI](https://github.com/Thundercok/aio-messenger-cli).
- **[Verified Document Intake](https://github.com/Thundercok/verified-document-intake)** · *works locally, research frozen* — Workbench for selective verification of Vietnamese administrative-document fields. The pre-registered real-scan audit certified 3 of 12 batches against the portal listing (7 of 12 after adjudication against the page, done by agents, not a person), short of the certification threshold.

## Experiments

- **[local-lm-maker](https://github.com/Thundercok/local-lm-maker)** (formerly tool-lm) · *in progress* — A way to make a small private model for one narrow job, with training examples written by a local teacher model. On 386 human-written requests, a fine-tuned 0.5B model chose the right tool or refusal 90.2%, 84.7% and 78.2% of the time (three seeds), against 74.6% for tiny models trained from scratch on the same data. The from-scratch models do not yet hold on real prompts (25.0% on 128 logged prompts), and all labels come from rules or an AI agent, not people.
- **[Embodied Cross-Modal Perception](https://github.com/Thundercok/embodied-crossmodal-perception)** · *v0.3, desktop prototype* — Python reference core (alert arbitration, time-to-collision maths) for a chest-mounted assistive-perception app, plus a local FastAPI studio that runs on-device vision models (YOLO11n, Depth-Anything-V2-Small, MediaPipe) on a laptop; model weights are not in the repo. No Android code yet (`android/` holds a README only).
- **[Kirkification OMDP](https://github.com/Thundercok/kirkification-omdp)** · *not yet run* — Exploratory pipeline that tests whether meme-derived facial distortions with neutral captions shift a latent diffusion model when they enter its training data. Not run end to end yet; no result is claimed.

## Research Archive

- **[VRPTW Neural Hybrid Optimizer](https://github.com/Thundercok/vrptw-neural-hybrid-optimizer)** · *Archived; manuscript in review* — DDQN, ALNS, and HiGHS for vehicle routing with time windows. Equal-wall-clock evaluation on 74 instances found no detectable fleet-size difference at the 300-second budget.

## Completed

- **[GlowUp — Beauty AI Consultant](https://github.com/Thundercok/beauty-ai-consultant)** — Skin analysis and virtual makeup that run in the browser (photos are not uploaded), using computer vision and colour science. The PlanckPhys white-balance study in the repo is a draft and has not been validated on real captures.
