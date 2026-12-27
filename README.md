Portfolio: [thundercok.github.io](https://thundercok.github.io)

## Software & Tools

Each line says how far it has been checked: *works locally* (its tests pass on a computer), *on one device* (run on the author's hardware), or *in progress*.

- **[RAT — Recursive Agentic Tasking](https://github.com/Thundercok/recursive-agentic-tasking-harness)** · *works locally* — Local-first harness that sends prompts to agent CLIs (Claude Code, Antigravity, Ollama) by fixed rules, with a Thompson-sampling bandit learning in shadow mode. One-shot runs and races work in throwaway Git worktrees; a rule-based verifier checks agents' claims against their logs and diffs. Terminal shell and Web Desk.
- **[Agent-P](https://github.com/Thundercok/agent-p)** · *works locally* — PDF reader in the browser: local lexical search plus a 2.2 MB static-embedding model, page-grounded explanations, optional in-browser generation. OCR and the optional models download on first use.
- **[TempoTec V1 Multitool](https://github.com/Thundercok/tempotec-v1-multitool)** · *alpha, on one device* — Native C music player and pocket Linux toolkit that replaces the stock system of the TempoTec Variations V1. Several features are tested on a computer only; the README lists which.
- **[Discreet Messenger](https://github.com/Thundercok/discrete-messenger)** · *in progress* — Local-first Facebook Messenger client: Rust TUI and a 127.0.0.1 web UI. Encrypted chats are implemented and unit-tested; real-account verification is in progress. Successor of [AIO Messenger CLI](https://github.com/Thundercok/aio-messenger-cli).
- **[Verified Document Intake](https://github.com/Thundercok/verified-document-intake)** · *works locally, research frozen* — Workbench for selective verification of Vietnamese administrative-document fields. The pre-registered real-scan audit certified 3 of 12 batches against the portal listing (7 of 12 after adjudication against the page, done by agents, not a person), short of the certification threshold.

## Experiments

- **[tool-lm](https://github.com/Thundercok/tool-lm)** · *simulation only* — Small from-scratch decoder-only Transformer (1M–12M parameters) that turns short requests into one strict JSON routing decision for RAT and Agent-P, with abstention, plus a learn-from-corrections loop driven by simulated correctors. The loop has no published result yet: no loop runs are committed. Its held-out split uses templates and word pools that neither training nor the work stream uses.
- **[Embodied Cross-Modal Perception](https://github.com/Thundercok/embodied-crossmodal-perception)** · *v0.1, reference core* — Pure-Python alert arbitration and time-to-collision maths for a chest-mounted assistive-perception app. No Android code or model calls yet.
- **[Kirkification OMDP](https://github.com/Thundercok/kirkification-omdp)** · *not yet run* — Exploratory pipeline that tests whether meme-derived facial distortions with neutral captions shift a latent diffusion model when they enter its training data. Not run end to end yet; no result is claimed.

## Research Archive

- **[VRPTW Neural Hybrid Optimizer](https://github.com/Thundercok/vrptw-neural-hybrid-optimizer)** · *Archived; manuscript in review* — DDQN, ALNS, and HiGHS for vehicle routing with time windows. Equal-wall-clock evaluation on 74 instances found no detectable fleet-size difference at the 300-second budget.

## Completed

- **[GlowUp — Beauty AI Consultant](https://github.com/Thundercok/beauty-ai-consultant)** — Skin analysis and virtual makeup that run in the browser (photos are not uploaded), using computer vision and colour science. The PlanckPhys white-balance study in the repo is a draft and has not been validated on real captures.
