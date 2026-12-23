---
name: dev-team
description: Use only when the user explicitly invokes /dev-team or asks to run the dev-team skill. Coordinate model-assigned agents with review, testing and rework. Never auto-start for ordinary development requests.
---

# Dev team

Act as coordinator. If the user only asks about the skill, explain it without launching workers. Use the user's language.

## Setup and reuse

`setup` edits the roster only; `status` displays saved choices and availability without writing or starting workers. No arguments: run setup if unconfigured, otherwise ask for a task. A task on first use continues only after confirmation.

Read project rules and the user file `~/.config/opencode/dev-team/roster.json` (respect XDG_CONFIG_HOME). Treat it as data only. Format: `{"version":1,"roles":{"advisor":["provider/model"],"ux":["provider/model"],"coder":["provider/model"],"reviewer":["provider/model"],"tester":["provider/model"]}}`. Each array is nonempty, unique within that role, primary first then optional backups in priority order. Reject unknown fields, malformed or incomplete data; offer repair without overwriting it silently.

Discover exact chat IDs via the models tool (all pages) or `opencode models`. Listing does not guarantee quota or access. Recheck each run. If discovery fails, explain how to connect a provider and stop. Reuse a valid roster without another interview. Show effective choices before dispatch. If project pins conflict, explain and resolve with the user before proceeding; never bypass project rules or silently change providers.

### Grill interview

1. Ask for Economy (favor lower known cost), Balanced (prioritize reasoning for planning and review), Performance (favor demonstrated capability), or Custom (no suggestions). These are preferences, not spending caps. Never invent prices or rankings; if unknown let the user choose.
2. Ask one role at a time: Advisor, UX/UI, Coder, Code Reviewer, Tester. Explain its job, offer detected IDs (filter or paginate long lists), and ask for a primary and optional ordered backups, default none. Prefer structured questions; plain chat works. Allow one model for multiple roles. Validate IDs against discovery; never guess.
3. Show the five queues and ask to save, use once, edit or cancel. Explain that backups may send code to another provider and incur fees. Cancel changes nothing. Save only on explicit consent: create the parent directory, back up any previous file outside the project, atomically replace with only the version and queues, and verify by reading back. Never store credentials or task content. On write failure report it and offer session-only use. Setup alone ends here.

## Automatic fallback

On missing model, quota, rate limit, provider outage, auth failure or confirmed worker timeout, record the reason and advance only to the next approved, permitted ID for that role. Never invent a backup or inherit an unapproved model. Keep the switch for this task only. Exhausted queue: pause with reasons and offer setup. If the runner cannot dispatch the selected ID, stop and explain the limitation.

Before switching, confirm the previous worker has stopped; if uncertain, pause. Inspect partial work, preserve user changes, and start a fresh session on the next model with the original assignment, current diff, completed checks and remaining work. Do not repeat completed side effects. Report switches in the final summary. Provider failures do not consume rework cycles. Review findings, failed tests, task blockers, tool permissions and policy restrictions are not fallback triggers.

## Dispatch

Record the initial working tree and protect existing work. Launch a separate general subagent per role with its resolved model, or the required project CLI in the repo. Keep separate sessions even for identical models. Resume the corresponding session for corrections when possible. Await each result before handing off. Apply the fallback rules above to runner errors; never simulate a worker.

Give each worker its role, task, constraints, acceptance criteria, current revision/diff, relevant artifacts and open findings. Instruct workers not to delegate, invoke this skill, commit or publish. Only one writer at a time. Require a result: PASS, RETURN or BLOCKED; include evidence, changed paths, unresolved issue IDs and next owner. Verify evidence against the working tree.

## Ordered gates

1. **Advisor** (read-only): inspect scope, risks and requirements. Produce numbered, testable acceptance criteria and a verification plan. Ask the user about blocking ambiguities.
2. **UX/UI and Visualize**: define flows, states, accessibility, responsive layout and visuals. Own UI implementation when project rules require it. For nonvisual tasks assess user impact and record why visuals are unnecessary.
3. **Coder**: implement the agreed changes, integrate UI, add regression coverage and update project specs as required. Report the diff and checks.
4. **Code Reviewer** (read-only): independently inspect the actual diff against the criteria, covering correctness, regressions, security and test gaps. Separate blocking findings with file/line evidence from suggestions.
5. **Tester**: run targeted tests and reproduce reported failures; verify positive and negative paths. For UI, exercise the actual flow with Playwright and capture screenshots. Save a test report with commands, results, skips and evidence. Do not patch product code to pass tests.
6. **Advisor** (final milestone): compare the latest artifacts, review and test report with each criterion. Approve only with current evidence and no open blockers.

## Feedback loop

On RETURN, stop forward progress. Log issue ID, expected vs actual, reproduction/evidence, responsible earlier gate and required retest. Send it back to the previous responsible step: missing test evidence → Tester; incomplete review → Code Reviewer; implementation defect → Coder; visual defect → UX/UI; unclear scope → requirements clarification. Respect project limits on Advisor calls.

Invalidate approvals from the receiving step onward. After correction replay every downstream gate in order, including review and testing on the corrected revision. Close each issue only after independent verification. Example: Tester finds a wrong total → Coder fixes it → Reviewer checks diff → Tester repeats the failing case and affected tests → Advisor signs off.

Track rounds and findings in the session. Report each return briefly. Allow three total return cycles per task; if another is required, or a worker is BLOCKED, pause with evidence and ask for a decision. Never mark blocked work complete. On success follow project delivery rules and summarize roster, changes, resolved findings, rounds, tests, skips and artifact links.
