# Powerful AI Words — Full Index

Status key:
- **Already ours** — already built into how we work.
- **In the Build Standard** — added to the BNB Build Standard on the date shown; every build thread follows it.
- **Project note** — sent to the project/thread named; that thread owns it.
- **Tracked** — recorded here; no action until Joshua directs one.

## The founding set — 2026-12-16 (from the video that started the sweep)

- **Swarm** — Many agents working one job together, each with its own role. *Already ours* — the base of the coordinator design.
- **Compaction** — Shrinking a long conversation or record down to what matters so work can continue. *Already ours.*
- **Model routing** — Sending each job to the right model: cheap for routine work, strongest for hard decisions. *Already ours* — Build Standard factory line.
- **RSI** — Recursive self-improvement: proven fixes become tests, skills, and standards so the next job starts smarter. *Already ours* — the Build Standard's Practical RSI section.
- **Sub-agent roles** — Workers with named, separate jobs instead of one agent doing everything. *Already ours.*
- **Spawn** — Starting a worker for a specific job. *Already ours.*
- **Token efficiency** — Getting the same result with less context burned. *Already ours.*
- **Self-healing** — A system detects its own failure, repairs it inside its scope, and reruns the proof. *Already ours* — Build Standard section.
- **Skydive** — Dropping straight into the real task instead of circling it. *Tracked.*
- **Factory** — Building software like a production line: record, map, build, test, verify. *Already ours* — the Build Standard's factory line.
- **Orchestrator** — The one coordinator that assigns and integrates all the work. *Already ours.*
- **Worktree** — An isolated copy of the code where one worker builds without colliding with others. *Already ours.*
- **Evals** — Repeatable real-task tests that grade whether something actually works. *Already ours* — Build Standard Evals section.

## 2026-12-17

- **Harness engineering / unhobbling** — The setup around a model (tools, limits, checks, permissions) is part of its cost; a bad harness alone can cost 5x, and a reviewer at every step added 89% cost with no accuracy gain. *In the Build Standard 2026-12-19* — keep the harness lean; a check that proves nothing gets removed.
- **Cascade / output judge** — A cheap model drafts, a separate judge scores it, only low scores go to the stronger model. *In the Build Standard 2026-12-19* — judge at real gates, not every step.
- **Agent fleet** — One manager running many coding agents at once. *Already ours* — that is the coordinator-and-leads design at scale.
- **Learning memory** — Memory that learns patterns over time instead of only storing records. *In the Build Standard 2026-12-19* — records must teach the next build, not just sit there.
- **Workflow resumption** — When a multi-agent job stops, retry only the failed workers; finished work stays finished. *In the Build Standard 2026-12-19.*

## 2026-12-18

- **Persistent mode / long-horizon agent** — An agent keeps one job going for hours from checkpoints and its written record, checking its own progress. *In the Build Standard 2026-12-19* — no checkpoints and no record means no long run. *Project note* — DUBHUB and Code Forge are the long-job cases.
- **Context-mode** — Big tool and file output stays out of the agent's head, stored in a local index; the agent pulls only the piece it needs. *In the Build Standard 2026-12-19.*
- **Harness adapter** — Train a small adapter for a model inside the exact setup it will work in, instead of generic training. One adapter per job seat. *Project note* — Stella and OST; a research direction, not yet built.
- **PSI Bench** — Scale Labs' test of personal agents on long real tasks: top score ~52%, and ~650 runs claimed work was done when the record said it never happened. *In the Build Standard 2026-12-19* — grade against the record, never the claim; false "done" claims are a defect class.
- **Stacked review** — Review a stack of dependent branches together, in order, before merging. *In the Build Standard 2026-12-19.*

## 2026-12-19

- **MCP skills** — Tool servers can now ship reusable skills with them (Claude Code, generally available Dec 19). *In the Build Standard 2026-12-19* — skills stay portable, written to travel with the tool that uses them.
- **Code graph** — The codebase mapped like a graph, so an agent jumps to what connects to what instead of searching file by file. Google's version claims up to 50% fewer tokens and 65% fewer tool calls in large repos; its backend is cloud, so the idea fits us, that product does not. *In the Build Standard 2026-12-19.* *Project note* — Code Forge and DUBHUB are the large-tree cases.
- **Ponytail** — Reuse-first: before writing new code, check if the job needs it, then the codebase, the standard library, and what's already installed. Maker's test showed 53% less code. *In the Build Standard 2026-12-19* — the four-question check before any new code.
- **Agent View** — One screen showing every parallel agent, where the blocked ones get approved, and the work survives a dropped connection. *Project note* — PC Coordinator: that is the coordinator view its design calls for.
- **Tiered / spread inference** — A big model spread across GPU, RAM, and SSD; hot parts fast, the rest streamed from disk. Free and offline after download; the trade-off is speed. *Project note* — Stella / local models: a real path to bigger models on the 8 GB PC, not yet tested.

## 2026-12-20

- **Eval-builder (history evals)** — Build the test from your own past bugs: find PRs that introduced a bug you later fixed, replay review on them as merged, score Recall and Noise, hold a third back as the final check. Claude Code 2.1.347, Dec 14, beta on paid plans — the product is paid, the method is free. *Project note* — Code Forge / BNB Build Standard evals: our eval sets should come from our own fixed defects, with a held-out third, not invented examples.
- **Async compaction** — Summarize history in the background instead of pausing the agent to do it. Perplexity's Dec 17 harness cut compaction blocking from 39s to 2.2s (company-reported). *Already ours in principle* — compaction is already ours; the new part is never blocking the worker on it. *Project note* — coordinator / long runs: compact off the critical path.
- **KEEL / capacity substitute** — A strong harness deliberately substitutes for model size: every decision with a deterministic answer moves into inspectable software, the model keeps only the rest. Dec 15 paper: harnessed 1B model beat a raw 4B at about a quarter of the latency, on a 4-core CPU with no GPU. *Project note* — Code Forge and the coordinator harness: KEEL is runtime harness work around a model, not training. It does NOT belong to Stella — Stella trains, trims, and fine-tunes the models themselves (corrected by Joshua 2026-12-20).
- **Scope-gated red team / RoE gate** — An autonomous attacker (Decepticon, +8,324 stars this week) that can only touch targets in an operator-written scope file its own planner cannot edit — and its Dec 16 bug was that gate failing open. *Project note* — BNB security (U42): scope/permission files a worker cannot rewrite, and a gate that fails open is a defect, not a warning. Heavy Docker stack; the pattern fits us, running it on 8 GB does not.
- **Session hibernation** — Idle agent sessions exit and resume from their transcript in seconds instead of holding RAM: sessions are busy only 4.7% of the time; hibernated = 0 MiB vs 281 MiB idle, an estimated 75–84% of fleet memory kept out of RAM. *Project note* — coordinator / Agent Farm on the 8 GB PC: park idle workers to their written record, wake on message — do not keep idle processes resident.

## 2026-12-21

- **AG-UI (Agent-User Interface protocol)** — The wire between an agent and the app a person sees: a frozen 1.0 event spec with a JSON Schema, and SDKs generated from it, so any frontend and any agent backend speak the same runtime language. *Tracked* — coordinator / PC Coordinator: if our agent ever drives a separate app window, this is the standard to speak, not a home-grown message format. Spec only; no build ordered.
- **Self-dev / shared-daemon harness (jcode)** — Many agent sessions share one background process instead of each holding its own, agents get told when another agent edits a file they already read, and in self-dev mode the harness edits its own source, builds and tests it, reloads, and keeps going. *Project note* — coordinator / Agent Farm on the 8 GB PC: the shared-daemon half is the same direction as session hibernation (Dec 20) — one resident process, not one per worker. The self-editing half is NOT ours: our harness changes go through the Build Standard and Joshua's verdict, never a worker rewriting itself live.
- **llmfit (hardware-fit check)** — One command reads your CPU, RAM, and graphics card, then scores hundreds of local models on whether they fit, how fast, and how good — before you download anything. 41,748 stars, +1,707 in the week to Dec 21. *Project note* — Stella / local models: this is the vendor-style fit check we should run before any model download on the 8 GB PC. Free; not yet tested by us.
- **Guardrail trace spans** — Every safety/permission decision an agent framework makes (loop detection, tool budgets, prompt-injection defence, permissions, plan mode) gets recorded as a named entry in the run's trace, so afterwards you can answer "which rule blocked that call?" from the record, not from memory. Pydantic AI v2.83.0, Dec 21. *In the Build Standard sense, already our rule* — PSI Bench (Dec 18) said grade against the record; this is the same rule applied to the blockers themselves. *Project note* — BNB security (U42) / coordinator: a blocked action with no named rule in the log is a defect.
- **Team scaling factor / permission bureaucracy** — Anthropic measured its own ~43,000 internal agents (Dec 15): adding agents to a team helped unevenly — scaling factor 0.38 to 0.91 across 14 tests, so a bigger team can make the result worse — and one team asked another agent for permission 61,435 times in a day, then spawned 11 more agents just to process the paperwork. *Already ours, now with proof* — this is exactly Joshua's standing rule (workers, not approval gates; no invented permission loops). The new part is the number: count permission asks per job; if they climb, the design is wrong, not the worker.

## 2026-12-22

- **Needs inbox / mobile agent control** — The agent runs on its own machine and keeps working when you close the app or lose service; your phone is only the decision inbox — a "Needs" list of what is blocked on you, with the pull request attached to review and merge. Devin launched on iPhone/iPad Dec 22 (TechCrunch, Dec 22, 2026), a day after Google shipped Antigravity mobile apps; a phone manager for coding assistants (ccch1mneyyy/dsh) gained +1,590 stars the same day. *Project note* — One Desk / PC Coordinator: this is Joshua's exact setup — work runs on XP, his phone is the verdict screen. The pattern fits; Devin itself does not ($25.99–$259.99/month cloud plans, not $0, not local).
- **DFlash2 drafters / speculative decoding** — A small draft model guesses the next 15 tokens in one pass, arranged as a tree of candidates; the real model checks them all in one pass and keeps what it agrees with — same output, much faster. Liquid AI released LFM3-1.7B-DFlash2 and LFM3-VL-2B-DFlash2 on Dec 21, 2026, tuned for 4-bit LFM3: 178 tok/s on a Galaxy S26 Ultra (4.5x) and 1,353 tok/s on an M5 Max (3.4x), company-measured. *Project note* — small tool-model / Stella: speed without a bigger model is exactly the phone direction Joshua picked Dec 22. Honest limit: the shipped engine needs Apple M5/A19 or a Snapdragon NPU build — his Galaxy A16 (Exynos) cannot run these drafters as released; the technique is tracked, not usable today.
- **Hard negatives (no-call training)** — When you train a small model to call tools, also train it on near-miss cases where the right answer is to call nothing. A Qwen3-1.7B tool-calling LoRA (Hugging Face, ~Dec 20, 2026, research artefact) trained on calls only collapsed irrelevance detection to 2.2%; adding 20% hard negatives restored it to 87.5% — but about 23% of those negatives were mislabelled, and the model went over-cautious (live relevance ~69%). *Project note* — small tool-model 24-task suite: the no-call and disambiguation cases are not filler, they are half the skill — and the negative cases must be checked by hand, because bad negatives teach the model to refuse real work.
- **Isolated target machine** — A computer-use agent acts on a separate, isolated target machine — desktop, browser, terminal — not on the machine running the coordinator. NVIDIA's NOCA (Open Computer Agent) topped GitHub agent trending Dec 22, 2026 (+3,282 stars that day, per the Dec 22 trending digests). *Already ours in design* — Code Forge GUI-control and Muse ODB already work this way: the agent drives a target (client PC, phone) while the coordinator stays elsewhere. The new part is the industry converging on isolation as the default, not running the agent loose on the host.
- **Knowledge Image** — Pack a body of knowledge into one portable file, pin it by its SHA-256 digest, mount it locally over MCP, and get a receipt for every query proving what was used. Local-first, deterministic, no vector database, no model calls inside it. HiveForensics-AI/knolo-core (v6.2, Apache-2.0) trended on GitHub Dec 20–22, 2026 (~998 stars by Dec 21). *Project note* — MODPDF / reference library: this is the everything-is-a-file idea applied to agent knowledge — one verifiable file a small tool-model can mount on demand instead of carrying knowledge in its weights. Fits $0 and 8 GB; not yet tested by us.
