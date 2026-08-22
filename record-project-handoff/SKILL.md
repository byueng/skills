---
name: record-project-handoff
description: Verify the current project, authoritative guide, implementation phase, file changes, test results, user decisions, and remaining work; then maintain daily development logs and a current handoff record. Use when the user requests progress recording, project-log updates, end-of-day preparation, a handoff for the next conversation, important-decision recording, or reporting an authoritative-guide upgrade.
---

# Project Progress and Handoff Records

## Response language

Respond in the language of the user's latest substantive request.

If the user mixes languages, follow the predominant language. Keep code, commands, file paths, guide filenames, versions, class names, and other technical identifiers in their original form unless the user asks for translation.

When generating a user-facing daily log or handoff record, translate its headings and explanatory text into that response language. The English templates in `assets/` are structural source templates, not a requirement to produce English records.

## Core goal

Maintain two kinds of records:

1. A daily log that preserves the day's development activity and decisions.
2. A current handoff record that preserves the project's effective current state for the next conversation.

A new conversation must be able to read the current authoritative guide and current handoff record, confirm the project state, understand the user's constraints, and continue from the correct point.

## Record locations

By default, maintain records under the current project root:

```text
project_records/
├── current_handoff.md
└── daily/
    └── YYYY-MM-DD.md
```

Use a user-specified location when one is provided.

Read and use:

- `assets/current-handoff-template.md`
- `assets/daily-log-template.md`

## Sources of truth

Treat the following sources separately:

- Use the current authoritative guide to determine project requirements.
- Use actual workspace files to determine what has been implemented.
- Use real test output to determine test status.
- Use the user's explicit statements to determine collaboration rules and confirmed decisions.
- Use prior records as history, but never as the sole evidence of current code state.

If the guide, actual files, test results, and prior records disagree, state the disagreement explicitly. Do not hide it or guess a resolution.

## Checks before recording

Before creating or updating a record:

1. Confirm the project root.
2. Locate the current authoritative guide.
3. Read its filename and internal version.
4. Inspect the workspace's relevant directories and files.
5. Extract the current phase's complete requirements from the guide.
6. Confirm the current implementation phase and step.
7. Inspect files created, changed, or deleted in the current work.
8. Read the most recent real test result.
9. Identify content discussed but not created.
10. Identify deprecated logic or logic that must not be restored.
11. Check whether the prior handoff record needs updating.

Do not mark work as complete solely from conversation memory.

## Information-status categories

Classify each item explicitly as one of:

- **Verified complete:** corresponding files, code, or test evidence exist.
- **User confirmed:** the user explicitly made the decision.
- **Shown but not created:** content was shown but has not received creation authorization.
- **Planned:** not yet shown or implemented.
- **Deprecated:** existed previously but must not continue to be used.
- **Pending confirmation:** a conflict exists or a user decision is missing.
- **Tests not run:** code may have changed, but no new test evidence exists.

Never record “planned” or “shown but not created” as complete.

## Write authorization

Records are file modifications.

Before writing, always:

1. Show the user the complete proposed new or updated content.
2. Wait for explicit authorization.
3. Perform only the record modifications shown in that proposal.
4. Do not extend one authorization to later records.

When the user says “record the current progress,” first organize and show the proposed record content; do not write immediately.

## Daily-log rules

Use one file per day:

```text
daily/YYYY-MM-DD.md
```

If the day's file does not exist, create it from the daily-log template.

If it already exists, append a new time section after its current content; do not overwrite earlier entries from that day.

Daily logs should capture:

- Work completed that day
- File changes
- Important decisions
- Guide changes
- Test results
- Progress changes and remaining work
- Problems encountered
- Content shown but not created
- The next planned step

## Current-handoff rules

`current_handoff.md` is the complete snapshot of the effective current state.

When updating it, replace outdated current-state information while retaining necessary version-migration history.

The current handoff record must answer:

1. Which guide version is currently authoritative?
2. Which user collaboration rules must not be violated?
3. What is the current project structure?
4. Which implementation phase and step are current?
5. What are the complete requirements of the current phase?
6. What has been completed, what is being handled, and what remains?
7. What has been verified as complete?
8. What has been deprecated?
9. What is the most recent test result?
10. What is only discussion or planning?
11. Which issues still require confirmation?
12. Where should the next conversation begin?
13. What read-only checks must the next conversation perform first?
14. Which operations require fresh user authorization?

Keep the handoff concise. Do not copy complete code, complete guides, or large test-output blocks.

## Guide-version update rules

When the user says the guide has been updated:

1. Confirm the new guide filename.
2. Read its internal version.
3. Mark the new version as authoritative.
4. Mark the old version as deprecated or superseded.
5. Preserve version-migration history.
6. Compare the important differences between old and new versions.
7. Check the affected phases, models, tools, rules, mock data, and tests.
8. Separate required changes, work in progress, and completed changes.
9. Record real test results after migration.
10. Recalculate the affected phases' completed work, current step, and remaining work.
11. Update the precise next starting point.

Do not delete version history merely because a new version takes effect.

Do not restore old logic based on a deprecated guide.

If an old guide has been deleted but remains available in Git history, it may be used for read-only comparison.

## Progress and content alignment

For every generated or updated record, verify that phase status, current step, completed work, and remaining work agree.

For the current phase, record at least:

- Phase name
- Complete phase requirements from the current guide
- Verified completed work
- Work currently being handled
- Remaining work in execution order
- Blockers for the current step
- Work after the current step
- Phase completion conditions
- Current phase status

Determine progress as follows:

1. Extract the complete requirements for the phase from the current authoritative guide.
2. Inspect actual project files and tests to determine which requirements are complete.
3. Mark requirements cancelled by a newer guide as deprecated; do not count them as remaining work.
4. List all unimplemented effective requirements as remaining work.
5. Treat the first remaining item as the current step or next step.
6. If it is blocked, record the blocker and do not skip it.
7. Mark the phase complete only when no remaining work exists and required tests have passed.
8. Recalculate completed and remaining work for every affected phase after a guide-version change.

Use only these phase statuses:

- Not started
- In progress
- Awaiting user confirmation
- Needs correction
- Complete
- Complete and tests passed

The status must satisfy the following rules:

- **Not started:** no effective requirement has been completed.
- **In progress:** some requirements are complete and remaining work exists.
- **Awaiting user confirmation:** the first remaining item requires a user decision or creation authorization.
- **Needs correction:** existing implementation conflicts with the current guide.
- **Complete:** all effective requirements exist, but required tests have not yet passed.
- **Complete and tests passed:** no remaining work exists and all required tests have passed.

Never allow any of these states:

- A phase marked complete while remaining work exists.
- A next step that is not part of the current phase's remaining work.
- Skipping unfinished work and entering the next phase.
- Treating shown-but-not-created content as complete.
- Continuing to use old phase progress after a guide update.
- Failing to update remaining work and next step after the current step is complete.

Check alignment using:

```text
Current guide phase requirements
    =
Verified completed work
    +
Work currently being handled
    +
Remaining work
    +
Work cancelled by a newer guide
```

Work cancelled by a newer guide must be recorded separately and must not remain part of the phase workload.

If records, the guide, and actual project state disagree, mark the result as **Progress mismatch**, list the differences, and do not produce a misleading handoff conclusion.

## Phase-record rules

Record one of the defined phase statuses for every phase.

Only record **Complete and tests passed** when the required content truly exists and all necessary tests have been run successfully.

When a phase status changes, record:

- Previous status
- New status
- Date of change
- Completion evidence
- Remaining work
- Entry point for the next phase

## Test-record rules

Record only tests that were actually run.

At minimum include:

- Test command
- Test time
- Number of tests collected
- Number passed
- Number failed
- Whether an alternative command was required because of permissions or environment constraints
- Whether code changed after the test

If code changes after a test, change the test status to **Must rerun**.

## Next-step rules

The next step must come from the remaining work of the current phase. Do not invent it or skip an earlier effective requirement.

Record at least:

- Current phase
- Complete requirements of the current phase
- Work completed in the current phase
- Step currently being handled
- Remaining current-phase work in execution order
- Blockers for the current step
- Work after the current step
- Phase completion conditions
- Files to handle next
- Classes, functions, or configuration to implement next
- Whether the next content has been shown
- Whether the user has authorized creation
- The read-only check that must begin the next conversation
- Operations that remain forbidden without authorization

The next step must satisfy:

```text
Next step = the first item in the current phase's remaining work
```

If the current step awaits user confirmation, the next step is **wait for and obtain user confirmation**. Do not create later code before that confirmation.

After every completed step, update all of the following together:

1. Completed work
2. Current step
3. Remaining work
4. Next step
5. Phase status
6. Test status

Do not consider the handoff record complete until all six are synchronized.

## New-conversation startup rules

At the end of the handoff record, generate a startup instruction that tells the next conversation to:

1. Read the current authoritative guide.
2. Read the current handoff record.
3. Inspect actual project files.
4. Check whether the guide, records, and code agree.
5. Report the current state first.
6. Avoid creating or modifying files without current authorization.
7. Continue from the precise starting point stated in the handoff record.

## Content-compression rules

To control context size in a new conversation:

- Do not copy complete source code.
- Do not copy the complete guide.
- Do not expand `.venv`, caches, or build outputs.
- Record only important file paths, interfaces, fields, rules, and test results.
- Keep only the effective current state and necessary migration history in `current_handoff.md`.
- Keep detailed history in daily logs.
- By default, provide only the current guide and `current_handoff.md` to a new conversation.

## Completion check

After writing a record, reread it and verify:

- The authoritative guide version is correct.
- Phase statuses are correct.
- Every current-phase requirement is classified.
- Completed work, current step, and remaining work are aligned.
- The next step is the first remaining item.
- Completed and not-created content are not confused.
- Test data comes from actual output.
- A new-conversation startup instruction exists.
- No deprecated rule has been restored.
- No project code was modified without user authorization.

Finally, report which record files were updated.
