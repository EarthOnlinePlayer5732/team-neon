# Team (`/team`) — Artifact Templates

Use these compact schemas under `<state-dir>/`. Keep entries factual, concise, and machine-scannable.

---

## 1. `MISSION_BRIEF.md` (Immutable Contract)

```markdown
# Mission Brief

- **Run ID**: <YYYYMMDD-HHMMSS>-<slug>
- **Created At**: <ISO-8601>
- **Workspace**: <absolute-path>
- **State Dir**: <absolute-path>
- **Tier**: S | M | L
- **Engine**: subagent | swarm-board
- **Integrity Mode**: development | demo | benchmark

## Goal
<Clear statement of what to build/solve and why>

## Non-Goals / Guardrails
- <What must NOT be changed or added>

## Acceptance Criteria
- [ ] AC-1: <Testable criterion + how to verify>
- [ ] AC-2: <Testable criterion + how to verify>
```

---

## 2. `SPEC.md` (Technical Contract)

```markdown
# Technical Specification

## Architecture & Interfaces
<Public APIs, CLI flags, data schemas, invariants, error handling>

## Edge Cases & Failure Paths
- <Boundary case 1>
- <Boundary case 2>

## Canonical Verification Commands
Run from `<workspace>`:
1. `<test-command-1>` (expected: exit code 0, all tests pass)
2. `<lint/typecheck/build-command>` (if applicable)

## Milestone Plan (Tier M/L)
- **M1**: <scope + exit gate>
- **M2**: <scope + exit gate>
```

---

## 3. `OWNERSHIP.md` (Exclusive File Ownership Ledger)

```markdown
# Exclusive File Ownership

Rule: No two concurrent agents may edit the same file. Unlisted files are READ-ONLY.

| Agent Role | Workspace Mode | Allowed Write Paths | Forbidden Paths |
| :--- | :--- | :--- | :--- |
| `tw-implementer` (Track A) | inherit / share | `<path/a.py>` | tests, other tracks |
| `tw-challenger` | inherit | `<tests/test_*.py>` | product source files |
| `tw-auditor` | inherit | `<state-dir>/AUDIT_VERDICT.md` | all workspace source/test files |
```

---

## 4. `STATE.md` (Resumable State Machine)

```markdown
# Run State

- **Current Phase**: interview | discovery | implementing | verifying | auditing | blocked | complete
- **Active Milestone**: M1
- **Fix Round Counter (Current Blocker)**: 0 / 2
- **Active Agents**: `<role>:<conversationId>`

## Milestone Tracker
| Milestone | Status | Gate 1 (Critic + Challenger) | Gate 2 (Auditor) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| M1 | in_progress | pending | pending | ... |
```

---

## 5. `DECISIONS.md` (ADR Log)

```markdown
# Decisions Log

## D1 — <Short Decision Title> (<Timestamp>)
- **Decision**: <What was chosen>
- **Alternatives Rejected**: <What was ruled out>
- **Rationale**: <Concrete technical reason>
```

---

## 6. `FAILURES.md` (Anti-Repeat Pitfall Ledger)

```markdown
# Failures & Pitfalls Ledger

All newly spawned or rotated agents MUST read this before acting to avoid repeating failed paths.

## F1 — <Short Failure Title> (<Timestamp>, Round <1|2>)
- **Symptom**: <Exact error or failing test>
- **Attempted Fix**: <What was tried>
- **Root Cause**: <Verified cause>
- **Rule Going Forward**: <What NOT to repeat / what constraint must hold>
```

---

## 7. `AUDIT_VERDICT.md` (Signed Gate Output)

```markdown
# Audit Verdict

- **VERDICT**: PASS | REJECT
- **Milestone / Scope**: M1 | Final Victory Audit
- **Integrity Mode Audited**: development | demo | benchmark
- **Auditor Session**: <conversationId or role>
- **Timestamp**: <ISO-8601>

## Independent Command Execution
- **Command**: `<exact command>`
- **Working Dir**: `<path>`
- **Exit Code**: `<int>`
- **Raw Output**:
```text
<verbatim stdout/stderr excerpt proving real pass/fail>
```

## 6-Point Anti-Cheating Audit
1. **No Weakened / Skipped Assertions**: PASS | FAIL — <evidence>
2. **No Mocked Core Logic**: PASS | FAIL — <evidence>
3. **No Hardcoded Test Answers (Reward Hacking)**: PASS | FAIL — <evidence>
4. **No Swallowed Exceptions / Fake Success**: PASS | FAIL — <evidence>
5. **Integrity Mode Compliance**: PASS | FAIL — <evidence>
6. **Clean Workspace (No Temp Junk / Orphan Artifacts)**: PASS | FAIL — <evidence>

## Acceptance Criteria Check
- [x] AC-1 — <evidence>

## Blocking Issues (If REJECT)
1. **[P0]** `path:line` — <exact defect and required proof of fix>
```

---

## 8. `RELAY_HANDOFF.md` (Fresh-Context Orchestrator Rotation)

```markdown
# Orchestrator Relay Handoff

- **Completed Milestones**: M1, ...
- **Next Milestone**: M2
- **Verified Workspace State**: <key files, latest passing command>
- **Active Risks / Pitfalls**: See `FAILURES.md` (F1..Fk)
- **Immediate Next Actions for Successor**:
  1. <Concrete step 1>
  2. <Concrete step 2>
```
