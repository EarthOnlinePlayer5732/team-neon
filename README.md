<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="Team (Neon) Logo" />
</p>

<h1 align="center">Team (Neon) — <code>/team</code></h1>

<p align="center">
  <b>Model-inheriting multi-agent engineering &amp; research team plugin for Google Antigravity</b><br />
  English · <a href="./README.zh-CN.md">简体中文</a>
</p>

---

## Why `/team`?

Antigravity's built-in `/teamwork` pins its internal roles (`teamwork`, `teamwork_orchestrator`, `teamwork_implementer`, `teamwork_test_writer`, etc.) to `Gemini 4 Hydrogen`, even when your primary conversation runs on **Gemini 4 Neon**—and lightweight tasks skip independent victory auditing while running as an opaque black box.

**`team-neon`** packages a complete, open, customizable `/team` plugin where **every role explicitly inherits your active conversation model (`model: inherit`)** and adds hard engineering guardrails:

- **100% Model Inheritance (True Neon Team)**: All 6 bundled subagents declare `model: inherit` (never downgrading to `flash`/`pro` tiers). Run your main chat on single-model **Gemini 4 Neon**, and the entire team runs on Neon—and automatically upgrades with future models.
- **Dual Execution Engines**:
  - **Subagent Hierarchy (default)**: Isolated contexts, structured state ledger (`.team/<run-id>/`), and milestone handoff rotation.
  - **Live Swarm Board (`[board]`)**: Runs the same Teamwork roles on Antigravity's live Swarm message board UI, with optional cross-model review (e.g., implement on Neon, review on a second model).
- **Adaptive S / M / L Sizing**: Lightweight 1–3 file tasks skip unnecessary relay layers (`[fast]`), while still enforcing an independent black-box test + final audit.
- **Tool-Level Read-Only Isolation**: `tw-explorer` and `tw-critic` physically omit `write_file` and `edit_file` in their tool allowlists—preventing reviewers from colliding with active implementers.
- **Mandatory 6-Point Anti-Cheating Audit**: Every run must be signed off (`VERDICT: PASS`) by `tw-auditor` after independently re-running canonical commands and auditing for weakened/skipped assertions, mocked core logic, hardcoded test answers, swallowed exceptions, Integrity Mode breaches, and workspace junk.
- **Anti-Rot Memory & Circuit Breaker**: Persists `DECISIONS.md` and `FAILURES.md` (pitfall ledger read by every newly spawned or rotated agent), enforces a **2-round fix circuit breaker** before escalating root causes, and supports **`[resume <state-dir>]`** checkpoint recovery.

---

## Architecture

```mermaid
flowchart LR
  User["User (/team)"] --> Cmd["Commander (Main Session)"]
  Cmd -->|"3-question interview"| Brief["MISSION_BRIEF.md + STATE.md"]
  Brief -->|"Tier S"| ImplS["tw-implementer"]
  Brief -->|"Tier S"| ChalS["tw-challenger (Black-Box)"]
  ImplS --> AudS["tw-auditor (6-Point Gate)"]
  ChalS --> AudS
  Brief -->|"Tier M / L"| Orch["tw-orchestrator"]
  Orch --> Exp["tw-explorer (Read-Only)"]
  Orch --> Impl["tw-implementer (Exclusive Files)"]
  Orch --> Chal["tw-challenger (Black-Box Tests)"]
  Impl --> Crit["tw-critic (Read-Only Review)"]
  Crit --> Aud["tw-auditor (PASS / REJECT)"]
  Chal --> Aud
  Brief -->|"[board] engine"| Swarm["Swarm Live Board UI"]
```

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/EarthOnlinePlayer5732/team-neon
```

### Option 2: Antigravity App / IDE (Manual Clone)

Clone directly into Antigravity's global plugins directory under the folder name `team`:

**macOS / Linux:**
```bash
git clone https://github.com/EarthOnlinePlayer5732/team-neon.git ~/.gemini/config/plugins/team
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/EarthOnlinePlayer5732/team-neon.git "$HOME\.gemini\config\plugins\team"
```

Open a new conversation (or check **Customizations > Installed** in the Antigravity App) to confirm **Team (Neon)** is enabled.

### Updating

```bash
git -C ~/.gemini/config/plugins/team pull --ff-only
```

---

## Usage

> **Important**: Select single-model **`Gemini 4 Neon`** in the model picker before invoking `/team` (avoid default `Orchestrator`, which routes execution turns to Hydrogen unless you set its Executor Model to Neon in **Settings > Models > Orchestrator Settings**).

```text
/team <your goal>
```

### Optional Leading Flags (Combinable)

| Flag | Effect |
| :--- | :--- |
| `[skip-interview]` | Skip the 3-question scoping interview and start immediately with defaults |
| `[fast]` | Force **Tier S (Light)** — direct parallel `tw-implementer` + `tw-challenger` → mandatory `tw-auditor` |
| `[deep]` | Force **Tier L (Deep)** — multi-milestone roadmap with fresh-context orchestrator rotation |
| `[board]` | Run on the **Live Swarm Board** UI (all workers inherit Neon; supports requesting cross-model review) |
| `[resume <state-dir>]` | Resume from an existing `.team/<run-id>/` directory without redoing passed milestones |

### Examples

```text
/team Refactor the billing service into an idempotent state machine with concurrency tests
/team [fast] [skip-interview] Build a Python CLI config validator with black-box unit tests
/team [board] Optimize three ETL pipelines in parallel and have critic/challenger audit the diffs
/team [resume .team/20261207-023000-billing] Continue remaining milestones
```

---

## Bundled Roles

All 6 subagents are declared under [`agents/`](./agents/) with `model: inherit`, `subagent: true`, and `mainAgent: false`:

| Agent | Role | Tool Boundary | Model |
| :--- | :--- | :--- | :--- |
| `tw-orchestrator` | Milestone planner, file-ownership lock manager & baton rotator | Full tools + `invoke_subagent` / `manage_subagents` + MCP | `inherit` |
| `tw-explorer` | Codebase & architecture scout | **Physically read-only** (no `write_file` / `edit_file`) | `inherit` |
| `tw-implementer` | Focused author within exclusive files in `OWNERSHIP.md` | Full dev tools + MCP | `inherit` |
| `tw-critic` | Zero-context code reviewer (`P0`/`P1`/`P2` grading) | **Physically read-only** (no `write_file` / `edit_file`) | `inherit` |
| `tw-challenger` | Adversarial black-box & stress-test author | `read_file`, `write_file`, `edit_file`, `run_command` (tests only) | `inherit` |
| `tw-auditor` | Independent final gate & 6-point anti-cheating auditor | `read_file`, `write_file` (`AUDIT_VERDICT.md` only), `run_command` (no `edit_file`) | `inherit` |

---

## State Artifacts (`.team/<run-id>/`)

Templates live in [`skills/team/references/templates.md`](./skills/team/references/templates.md):

- `MISSION_BRIEF.md` — Approved contract, acceptance criteria, integrity mode (`development` / `demo` / `benchmark`)
- `SPEC.md` — Technical interfaces, edge cases, canonical verification command(s)
- `OWNERSHIP.md` — Exclusive file-ownership table preventing concurrent write collisions
- `STATE.md` — Live milestone tracker & fix-round counters (enables `[resume]`)
- `DECISIONS.md` — Concise ADR log
- `FAILURES.md` — Append-only pitfall ledger read by every new/rotated agent
- `AUDIT_VERDICT.md` — Signed `PASS`/`REJECT` report with verbatim command output & 6-point anti-cheating audit
- `RELAY_HANDOFF.md` — Fresh-context orchestrator handoff between Tier L milestones

---

## Trade-Offs to Keep in Mind

- **Quota & Latency**: Running every role on Gemini 4 Neon significantly increases reasoning depth over Hydrogen, at the cost of higher quota usage and thinking time per turn. Use `[fast]` for small tasks to skip unnecessary orchestration hops.
- **General Purpose**: Focuses on rigorous software engineering and research workflows rather than native `/teamwork`'s server-side Lean 4 theorem-proving tournament path. Because every role is plain Markdown under `agents/`, you can add specialized roles in minutes.

---

## Community & Links

- [LINUX DO](https://linux.do/) — Where possible begins. A welcoming tech community for developers and open-source enthusiasts.

---

## License

[MIT](./LICENSE)
