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
