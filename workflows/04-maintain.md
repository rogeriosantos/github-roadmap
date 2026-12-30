# 4. Maintain and recover

## Repeated invocation

Re-read the kit at one revision and discover the target again. The existing managed records are durable state, but their claims still need current evidence. Build a fresh inventory, match stable identities, and reconcile actual differences. Do not treat an old conversation or local temporary file as more authoritative than current GitHub records and user decisions.

On repeated runs:

- Reuse existing issues, including closed tasks with legitimate completion evidence.
- Reflect new evidence without equating a build, merge, or tag with release.
- Keep proposals separate and keep user-paused work paused.
- Report default-branch work separately from local or feature-branch work.
- Preserve human priorities and acceptance changes; report unresolved contradictions.
- Refine near-term task detail when its phase becomes next, within approved scope.
- Propose cancellation or replacement when a task is obsolete. Do not delete, automatically close, or silently remove it from the historical roadmap.
- If an overview was closed by a person, report it and the required reopen action. Do not create a replacement. Reopen the same issue only when user instructions explicitly authorize it.

## Completion points during an active task

If the agent is already performing authorized project work under this kit, reconcile after a material checkpoint: accepted plan change, completed verification, release, newly discovered blocker, or final handover. Batch related changes rather than posting every edit or test execution. Do not start implementation merely because a planned task exists.

A session ending cannot guarantee future updates. Say when the record was last substantively updated; do not claim live or automatic background maintenance. Installing GitHub Actions, a scheduler, webhooks, or a bot is outside this kit's default scope.

## Recover a partial run

1. Re-establish target identity and read a complete open/closed issue inventory.
2. Find exact record markers. Reuse existing successful creates even if their links are unfinished. If markers duplicate, stop the affected path and list the conflicting URLs.
3. Compare current content and human edits with the intended plan. Do not restore an old snapshot over newer content.
4. Fill pending links and missing records in dependency order. A task published before an overview is recoverable; it is not a reason to create the task again.
5. Update overviews only from the verified task inventory. Read back changed records and run the acceptance checklist.
6. Report either a verified complete run or the exact remaining partial state.

## Blocker report format

```text
Result: blocked | partial
Target: <repository, or unresolved>
Inspected: <sources and baseline>
Blocker: <specific missing fact, conflict, unavailable file, or permission>
Affected work: <what could not be published or verified>
Published safely: <actual URLs, or none>
To unblock: <smallest required input or access change>
```

Do not ask routine preference questions or present a setup interview. Consolidate real blockers into one report. A target with no goal, a missing GitHub repository, inaccessible kit files, unclear publication authority, or missing issue-write permission cannot be fixed by fabricating content or claiming success.
