---
title: "Harness² Tutorial: Recursive Agent Harnessing"
tags: ["research", "harness-engineering", "harness2"]
last_updated: 2026-12-19
---

# Harness² Tutorial: Recursive Agent Harnessing

> "A **harness** is the system around a model that enables it to act as an agent: prompts, tools, memory, skills, orchestration, and more. **Harnessing** is the process of optimizing that system." [Harness² README](https://github.com/google-research/harness2)

## Intent
- Explain what Google Research's [Harness²](https://github.com/google-research/harness2) does: it improves an agent's harness **for each new task**, without changing model weights and without seeing the correct answer.
- Walk through the code path of one **Propose–Probe–Compose** step and the per-domain **experience library**.
- Get you from `git clone` to a working local demo (no credentials, no cost), then to a small real benchmark run.
- Show what you must write to point Harness² at your own tasks.

## Use when
- You run OpenCode or Codex agents and want the harness to improve from evidence, not from guesswork.
- You want to read or reproduce the paper *Harness²: Recursive Agent Harnessing for an Open World* (arXiv 2610.14224).
- You use Copilot or another tool that Harness² can't drive. Read this page for the method, then use the manual version in [Harness Improvement Loop for Copilot Agents](./copilot-harness-improvement-loop.md).

---

## 1. Core ideas in five minutes

### The eight editable components
Harness² treats the harness as a tree of files. On the default OpenCode executor they map to these paths (from `harness2/substrate/opencode.py`):

| # | Component | Role | OpenCode path |
|---|---|---|---|
| c1 | System prompt | Builds context | `systemprompt.md` |
| c2 | Guardrails | Builds context | `guardrails.md` |
| c3 | Memory | Builds context | `LongTermMEMORY.md` |
| c4 | Tool guidance | Tool interface | `tool_descriptions/tool_guidance.md` |
| c5 | Subagents | Delegation | `sub_agents/<name>/AGENT.md` |
| c6 | Skills | Builds context | `skills/<name>/SKILL.md` |
| c7 | Scripts | Tool interface | `scripts/<name>.py` |
| c8 | Plugins | Middleware | `plugin/<name>.ts` |

The four always-on files (c1–c4) share a cap of 24,000 characters, because "every token here competes with the agent's own output budget". Edits follow an **omitted-is-inherited** contract: a proposal writes only the files it changes.

### Two levels of recursion

| Level | Scope | What changes | Stored where |
|---|---|---|---|
| **Task-level** | One task | The *execution harness*, through Propose–Probe–Compose | The run directory for that task |
| **Harnessing-level** | All tasks in a domain | The *improvement harness*: adopted harnesses + evidence-backed lessons | `library/<run>/<mode>/<domain>/` |

### The rule that makes it work in an "open world"
The improver **never sees a score, a rubric, or a reference answer**. It compares *behaviour* between runs of the same task. The code enforces this:
- `BenchPrompts` refuses any prompt text containing `benchmark`, `evaluation`, `grader`, `rubric` or `score`. Prompts must "describe the WORK, not its measurement".
- `RunView`, the object the method sees for each rollout, "never carries a score".
- `assert_tree_has_no_grader_verdicts` rejects any harness file that contains grader output.
- The judge runs only **after** selection has committed (`harness2-judge` is a separate command).

---

## 2. One Propose–Probe–Compose step, in detail

For a task and a budget `k`, each mode runs **4k executions and 3k improvement stages** (`harness2/core/recursion.py`).

```text
               ┌── base1 … basek ── k reference runs of the unchanged harness
               │
  PROPOSE ─────┼── inv1 … invk ──── k "invariant" (general) edits
               ├── dom1 … domk ──── k domain-specific edits
               │
  PROBE ───────┼── run each candidate harness on the SAME task
               │
  COMPOSE ─────┼── agg1 … aggk ──── k compositions built from the behavioural
               │                    contrasts between all runs above
  SELECT ──────┼── a selector model picks one composed final (anonymised ids)
               │
  REFLECT ─────└── EXPERIENCE.md: what each edit did + one transferable lesson
                   → appended to the domain library for the next task
```

That diagram is **parallel** recursion (on disk `agg`). **Sequential** recursion (on disk `seq`) runs the same propose → probe → compose cycle `k` times in a row. Each round starts from the previous round's harness and evidence, and produces `c1 … ck`.

| | Parallel (`--mode parallel`) | Sequential (`--mode sequential`) |
|---|---|---|
| Shape | Wide: `k` general + `k` domain candidates at once | Deep: `k` successive refinements |
| Final pool | `agg1 … aggk` | `c1 … ck` |
| Pick when | You want to explore many ideas on one task | One good fix tends to reveal the next problem |
| Paper's summary | "explores wider" | "refines deeper" |

Robustness details worth knowing:
- An **invalid proposal** (broken file layout, cap exceeded, a skill with no trigger line) is retried once with the validator's error message. If it fails again, the stage keeps the current harness.
- The **selection pool holds only the `k` finals**. The base runs are not in it, so the step never "abstains". With `k=1` there is a single final, so selection is trivial.
- A skill nobody triggers is useless, so Harness² **auto-adds a trigger line** to `guardrails.md`: "When …, load the `<name>` skill."

---

## 3. Hands-on 1: the local demo (no credentials, no cost)

The demo uses the real recursion, selection and library code. It swaps the models for scripted editors and runs a real Python script as the "agent".

**Requirements:** Linux, Python 3.12 (3.13 also works for the package), [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/google-research/harness2
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Expected tail of the output:

```text
  [accounting] 1/2 ok           ledger-1
  [accounting] 2/2 ok           ledger-2
Local demo: 2 tasks completed; 0 failed. …/runs/demo/demo.json
```

### What the demo is testing
The task is "Sum every signed amount in `ledger.csv`". The base harness ships `scripts/summarize.py` with a planted bug: it keeps only `amount > 0`, so credits are dropped.

| Run | `ledger-1` answer | Why |
|---|---|---|
| `base1` (unchanged harness) | `Total: 105.25` | Ignores the `-20.10` credit |
| `agg1` (composed harness) | `Total: 85.15` | The edit removed the positive-only filter |

### What to open afterwards

```bash
cat runs/demo/demo.json                                         # 28 executions, 32 editor calls
ls  runs/demo/executions/demo-oc-agg2/ledger-1/                 # base1 base2 inv1 inv2 dom1 dom2 agg1 agg2
cat runs/demo/library/k2/agg/accounting/INDEX.md                # the domain library
cat runs/demo/library/k2/agg/accounting/harnesses/ledger-1/EXPERIENCE.md
```

The counts match section 2. Per task, parallel runs 8 executions (4k) and sequential reuses the shared bases and runs 6 more: 2 × (8 + 6) = **28**. Each mode has 6 stages (3k) plus one selection and one reflection call: 2 × 2 × (6 + 2) = **32**.

`EXPERIENCE.md` shows the shape of a library entry:

```markdown
## What each edit did
component: scripts/summarize.py
change: dropped the positive-only filter from the amount sum
observed: the probe total included the credits the base run omitted
verdict: helped

## Transferable lesson
- **cue**: When a ledger includes credits and debits
- **lesson**: Include both signs when summing in scripts/summarize.py.
- **evidence**: … removing the positive-only filter changed the probe total …
- **confidence**: high for this observed arithmetic contrast
```

Note that `demo.json` reports `library_entries_before: 1` for `ledger-2`. The second task's improver could read the first task's lesson. That is harnessing-level recursion.

> **Honesty check:** the demo's scripted selector checks the arithmetic against the ledger, so it "knows" the answer. In real runs a model picks among anonymised deliverables, with no answer key.

---

## 4. Hands-on 2: a small real run on LAB

LAB is the legal-work benchmark (from [harveyai/harvey-labs](https://github.com/harveyai/harvey-labs)). It's the cheapest to try because you can limit it to one practice area and one task.

### 4.1 Install the prerequisites

```bash
sudo apt-get install -y git curl unzip ca-certificates pandoc poppler-utils   # LAB needs pandoc + poppler
# plus: Node.js 20+, the Google Cloud CLI; Docker only for WorkBuddy-Bench
```

### 4.2 Configure models

```bash
cp .env.example .env
gcloud auth application-default login
```

| `.env` key | Format | Meaning |
|---|---|---|
| `GOOGLE_CLOUD_PROJECT` | project id | Your Vertex AI project (`GOOGLE_CLOUD_LOCATION` defaults to `global`) |
| `HARNESS2_SOLVER_MODEL` | `provider/model` (OpenCode syntax) | The executor that does the task |
| `HARNESS2_IMPROVER_MODEL` | same format | Proposer/composer; empty = same as solver |
| `HARNESS2_JUDGE_MODEL` | bare model id | Grades results *after* selection |
| `HARNESS2_RUNS_DIR` | path | Output root; default `runs/` |

Agents and judges launched by Harness² don't inherit the tokens listed in `SCRUB_ENV` (`harness2/config.py`). If a tool in your harness needs, say, `GITHUB_TOKEN`, it won't get it.

### 4.3 Set up, check, preview, run, judge, report

```bash
harness2-setup lab                      # clones pinned upstream, applies patches, downloads tasks
harness2-check --bench lab              # deps, credentials, config; no model calls

harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1 --dry-run   # preview task selection

harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge  --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

Or run all four stages with the wrapper script: `bash scripts/run_lab.sh --only-domains antitrust-competition --max-tasks 1`.

> **Rule:** judge and report must use the **same** benchmark, executor, subset, `--k`, `--mode` and seed as the refinement run. Give each experiment its own `HARNESS2_RUNS_DIR`.

LAB reports **Partial** (the fraction of criteria passed) and **All-pass** (every criterion passed). To compare with the unimproved harness, run `harness2-judge --bases`, which writes `base_judged.json` next to `judged.json`.

---

## 5. Command and option cheat sheet

| Command / flag | Purpose |
|---|---|
| `harness2-setup <lab\|jb\|wb> [--dry-run]` | Install one benchmark (WorkBuddy also takes `--subset office\|web\|code`) |
| `harness2-check --bench <b>` | Validate the installation without model calls |
| `harness2 --bench <b> …` | Refinement run (resume by repeating the same command) |
| `harness2-judge` / `harness2-report` | Score and summarise, after selection |
| `--k K` | Task-level recursion budget |
| `--mode parallel\|sequential` | Recursion shape |
| `--substrate cx` | Codex executor instead of OpenCode (needs `harness2-bridge` for Gemini) |
| `--only-domains`, `--max-tasks` | Limit cost (`--max-tasks` is **per domain**) |
| `--workers N` | Run N domains at once; tasks within a domain stay in order |
| `--seed N` | Reproducible task order (doesn't control model sampling) |
| `--split-file … --split test` | Use a partition from `scripts/split_tasks.py` |

| Benchmark | Work | Groups tasks by | Extra deps |
|---|---|---|---|
| LAB (`lab`) | Legal | Practice area (1,143 tasks in total) | Pandoc, Poppler |
| JobBench (`jb`) | Professional occupations | Occupation directory | none |
| WorkBuddy-Bench (`wb`) | Office, web, code | `metadata.category` / `metadata.role` | Docker; custom Tencent licence |

---

## 6. Plug in your own tasks

The method talks to a benchmark only through the `BenchmarkAdapter` protocol (`harness2/core/spec.py`). `harness2/demo.py` is a complete, 165-line example to copy.

| Method | What you return |
|---|---|
| `tasks(split)` | Task ids in a **stable** order, so library state can be reproduced |
| `domain_of(task_id)` | The grouping unit, which decides which library a task reads and writes |
| `task_prompt(task_id)` | The task as the agent sees it, **with criteria and expected output removed** |
| `task_files(task_id)` | Optional source material |
| `execute(task_id, harness_dir, run_id)` | Run one rollout (idempotent by `run_id`). `harness_dir=None` means the base harness |
| `delivered(run_dir)` | Did the run produce the requested artifact? |
| `trajectory(run_dir, obs_trunc=…)` | A transcript in the `[ACTION]` / `[OBSERVATION]` / `[ERROR]` format |
| `deliverable_text(run_dir)` | The artifact as text |
| `base_harness()` | A directory holding the starting c1–c8 tree |
| `validate_tree(tree)` | Your own invariants. Raise `ValueError` with actionable prose: the message becomes retry feedback |
| `score(run_dir, task_id)` | The judge. `None` means "failed", never 0. Called only after selection |

Also set a `BenchSpec`: `BenchPrompts(work="…")` describes the work in practitioner terms, and `leak_globs` lists files the improver must never see (the demo hides `reference_answer.txt`).

---

## 7. Pitfalls and safety

| Pitfall | What happens | Fix |
|---|---|---|
| Executor has open internet | During validation, a Codex rollout on JobBench **downloaded its own task's rubric** without being asked | After setup, block `huggingface.co`, `hf.co`, `*.hf.co`, `github.com` and `raw.githubusercontent.com` at the network level (egress firewall or DNS). Report the restriction you used |
| Codex sandbox | Runs with its sandbox disabled | Use a dedicated VM or container |
| `harness2-bridge --host 0.0.0.0` | Binds to all network interfaces | Restrict access to the WorkBuddy containers |
| Full benchmark runs | Real API spend: 4k executions + 3k improver calls per task, per mode | Start with `--dry-run`, then one domain and `--max-tasks 1` |
| Changing models mid-experiment | Saved config blocks incompatible resumes | Use a new `HARNESS2_RUNS_DIR` |
| Judge `429 RESOURCE_EXHAUSTED` in `judge.log` | Task left unscored (not counted as zero) | Rerun `harness2-judge` later |
| JobBench data isn't pinned | Results drift across downloads | Report the revision in `.harness2-download.json` |
| `harness2-check` passes but run fails | The check doesn't test model access | Run a single task first |

---

## 8. Reported results

From the paper and README (the authors' numbers, not verified here). One Harness² step, GLM-5 and Gemini 3.5 Flash, four model–harness configurations:

| Benchmark | Best gain over the base harness |
|---|---|
| WorkBuddy-Bench | up to **+11.5** points |
| JobBench | up to **+4.5** points |
| LAB | up to **+11.8** pp partial pass rate |

The authors report further gains from raising the task-level recursion budget (`k`).

---

## 9. Takeaways for your own harness work
- **Probe edits on the same task.** Comparing two runs of one task gives a cleaner signal than comparing runs across different tasks.
- **Split edits into invariant and domain-specific.** This keeps general fixes apart from domain fixes, so the library stays clean.
- **Store the whole adopted harness plus one lesson with evidence**, not a summary. Retrieval stays simple: each domain reads only its own folder.
- **Keep the grader away from the improver**, both in prompts and in files. An improver that sees scores learns to chase the grader, not to do better work.

## Related pages
- [From Prompt to Context to Harness Engineering](../02-ai-agents/01-foundations/prompt-context-harness-engineering.md)
- [Harness Improvement Loop for Copilot Agents](./copilot-harness-improvement-loop.md): the manual, Copilot-only version
- [Copilot Backlog Agent Blueprint](./copilot-backlog-agent-blueprint.md): maps the eight components to Copilot files
- [DeepSeek Harness Tutorial](../05-tools/deepseek-harness-tutorial.md)

## References
- [Google Research – Harness²: Recursive Agent Harnessing for an Open World (GitHub)](https://github.com/google-research/harness2)
- [arXiv 2610.14224 — Harness²: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224)
- [Harness² project website](https://harness2.github.io)
