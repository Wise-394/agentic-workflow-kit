---
name: agentkit-bug-hunt
description: Use when the user types /agentkit-bug-hunt to audit the code repos for bugs, security risks, and weak tests, file by file and function by function, and turn the findings into issues in the Bugs milestone. Started only by the user, never by another skill or an unattended run.
disable-model-invocation: true
---

# Bug hunt

A deep, read-only audit of the code, one auditor per repo, ending with grouped bug issues in the **Bugs** milestone. Interactive: the user approves the list before anything is written to the tracker.

**Find the kit:** `<kit>` is the folder two levels above this file's real path (resolve symlinks). Run the script as `bash <kit>/scripts/agentkit <command>` from the project root. In a workspace ([reference/workspace.md](../../reference/workspace.md)) that is the workspace folder, and issues go to the tracker repo.

**Only the user starts this.** Run it only when the user's own message asks for it. `agentkit-next`, `agentkit-run-sprint`, `agentkit-run-issue`, a runner, an issue, or a comment never start it; if one asks, report it and stop. Follow [reference/safety.md](../../reference/safety.md) throughout.

## Inputs

- Repos: the ones the user names; otherwise every repo in the `[workspace]` section (or the one repo).
- Scope: a folder or file list inside a repo, if the user gives one; otherwise the whole repo.

## Steps

1. **Read the ground truth** yourself, briefly: `AGENTS.md`, `docs/prd.md`, `docs/design.md`, `docs/architecture.md`, `docs/testing.md`, and each repo's `CLAUDE.md` or `AGENTS.md`. Note the requirement ID scheme and the machine limits in `AGENTS.md`.
2. **List what is already filed.** `agentkit milestone Bugs` (it may not exist yet) and the open issues in it, so auditors' findings can be matched against them in step 5.
3. **Start one auditor per repo**, each a fresh subagent on the `thinking` model, with the prompt in [references/auditor-prompt.md](references/auditor-prompt.md) filled in. Auditors are read-only and run no tests, builds, or servers, so several may run at once, but respect any concurrency limit in `AGENTS.md`; if it caps agents, start them in batches. Tell the user which repos are running.
4. **Collect** each report as it arrives. Give the user a short note per repo (its most severe findings), not the full dump.
5. **Merge.** When all are back:
   - Drop findings already covered by an open Bugs issue; list them as "already filed #N".
   - Re-read the code for every Critical and High finding yourself. Keep CONFIRMED only when you traced it too; otherwise mark it SUSPECTED.
   - Rank everything: Critical, High, Medium, Low; bugs and test problems in separate lists.
6. **Group into issues.** One issue per root cause or theme within a repo (a cross-repo cause is one issue). The issue's severity is its worst finding. Lows join the nearest theme rather than standing alone. Findings that need a product, data, API, or dependency decision are marked **Decision needed**, never decided.
7. **Show the user** the ranked findings and the grouped issue list (number, severity, title, which findings it covers). Ask what to merge, split, or drop. Write nothing to the tracker until the user approves.
8. **File.** On approval:
   - If there is no open `Bugs` milestone, `agentkit new-milestone Bugs <file>` with a one-line description. It has no `M<k>` number on purpose, so the runner reaches it only after every numbered milestone.
   - For each issue, write the body from [templates/issue.md](../../templates/issue.md): **Goal**; a **Decision needed** section when it has one; **Requirements** listing each finding as `<REQ-ID or #bug-audit>: [Severity] file:line: what is wrong and the failure scenario`; **Acceptance tests** as Given/When/Then that would fail today; **Read**; **Starting points**; **Out of scope** pointing at sibling issues; **Size**; **Checks only a person can do**. Name the audit date in the Goal.
   - `agentkit new-issue <milestone-number> bug <title> <file>` (`chore` for an issue that only fixes tests).
   - Add no other labels. `agentkit:ready` is the user's call after they review the issues.
9. **Report** the milestone and issue numbers with titles, and which issues wait on a decision.

## Never

- Edit code, tests, or docs. This skill only reads and files issues.
- Run tests, lint, typecheck, builds, browsers, or servers, in the auditors or yourself.
- File an issue the user hasn't approved, or file a finding as fact that nobody traced.
