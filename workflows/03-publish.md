# 3. Publish and reconcile safely

## Stable identity

Identify records with these literal HTML comment formats in issue bodies:

```markdown
<!-- github-roadmap:record v1 kind=status id=status -->
<!-- github-roadmap:record v1 kind=roadmap id=roadmap -->
<!-- github-roadmap:record v1 kind=task id=task-<stable-slug> -->
```

Use exactly one identity marker per managed issue. IDs are unique inside the target repository and are never renumbered, reused or changed when a title, priority or phase changes. For new tasks, choose a short lowercase ASCII hyphenated slug describing the outcome, such as `task-password-reset`. Resolve a collision by adding a meaningful scope suffix. Reuse the published ID on every subsequent run.

Match existing markers across **all** open and closed issues before creating anything. Exclude PRs. Multiple issues sharing one identity are a conflict; do not pick a winner, delete duplicates or create another. Duplicate or malformed managed boundaries also block edits to that record.

## Adopt existing records carefully

For unmarked issues, match actual purpose, scope, decision history and links. Adopt an existing overview only when exactly one clearly serves the required purpose. Titles alone are insufficient. Adopt task issues only when their outcomes align. Ambiguous candidates block that adoption and any competing creation; report their URLs.

On adoption, preserve the original body byte-for-byte, append the identity marker and a clearly bounded managed section, and retain the original title, comments and state. If original text conflicts with the new summary, explain the discrepancy inside the managed section; never rewrite the original to erase it. Do not reproduce an enormous historical body inside the new summary.

For all records, replace only content inside this exact pair:

```markdown
<!-- github-roadmap:managed:start -->
Agent-maintained content goes here.
<!-- github-roadmap:managed:end -->
```

Everything outside the section is human-owned, including the identity marker after creation or adoption. Preserve it exactly. Humans may edit inside the managed section; the next run must inspect those edits as evidence. Preserve decisions and acceptance changes rather than regenerating blindly. Update task checkboxes only when evidence supports the change. If a human change contradicts the plan and cannot be resolved, leave the affected section unchanged and report the conflict.

## Write sequence

1. Confirm target identity, audience, complete issue inventory, required permissions and applicable publication restrictions. If issue inventory is incomplete, do not create or adopt records or publish an authoritative rollup. Prepare a provisional change set and report the gap.
2. Show a concise preview in the conversation: records to create/adopt/update, material scope or state changes, assumptions and unresolved conflicts. Do not wait for another confirmation unless an applicable instruction requires it.
3. Take a pre-write snapshot of every issue to change: body, title, state and available update metadata. Keep it in session memory or a safe temporary location, never commit it to the target project.
4. Create missing task issues first, using their stable identity and managed section in the initial body. Sort by dependencies; stop for dependency cycles. For dependencies or parent overviews not yet assigned URLs, say `Pending link: task-password-reset`, `Pending link: roadmap`, or `Pending link: status` as appropriate, using the actual stable ID instead of guessing a number. Existing reused tasks need not be adopted merely to link them.
5. Resolve task dependency links after task URLs are known. Create the roadmap next, linking tasks; create status next, linking the roadmap. Once both exist, finish reciprocal overview links and any new managed-task parent links. Temporary pending links are allowed only during an explicitly partial run, never at successful completion.
6. Reconcile existing managed tasks and overview sections from the same inventory and evidence. Keep human-owned fields, issue state, labels, assignees and milestones unchanged. New overview titles use the templates. Do not add comments just to announce each sync.
7. Before every update, fetch the issue again and compare it with the snapshot. On any relevant change, re-read and reconcile. If no resolution is clear, skip that record and report a conflict. Avoid full-body writes based on stale content. Read-compare-write is best effort, not an atomic lock; report detected races and never claim concurrency is impossible.
8. Read back every created/updated record, including final markers, body, links and state. Check its managed content against the intended result. Retry a read failure within the limits below; do not blindly repeat the write. Complete the [acceptance checklist](../checks/acceptance.md).

## No-op, failures, and retry rules

Compare semantic content before setting a new timestamp. If only check time or source baseline metadata changed and there is no material claim/evidence change, leave the issue untouched and give the new inspected baseline in the conversation. Preserve ordering unless dependencies, established priority or meaning changed.

Treat GitHub publication as multiple separate operations, not a transaction. Keep a session ledger of operation, stable ID, returned URL, and verified outcome. Do not claim rollback or all-or-nothing publication.

- For a timed-out create, search a fresh complete inventory for the exact marker **before** retrying. Reuse one confirmed match; block on multiple matches. If absence cannot be established reliably, stop creation for that identity.
- For a timed-out update, read the current body first. If the intended content is present, verify it without rewriting. Otherwise rebase on current content before considering another write.
- For temporary failures, use the service's retry guidance and at most three attempts total per operation, including the first. Respect rate-limit retry times; if waiting is impractical, report a partial run and the earliest retry time. Never repeatedly retry authentication or permission failures.
- On failure, stop dependent writes. Independent safe work may continue. Preserve published issues, report partial state and remaining operations, and resume by markers on the next run.
- Never compensate by deleting issues, bulk closing tasks, or overwriting human changes.

GitHub issue creation has no universal cross-agent uniqueness guarantee. Another writer can race even after a fresh inventory. Recheck markers after writes; report duplicates as conflicts and stop affected rollups. Prefer one publishing agent at a time; do not manufacture a lock by changing repository settings.
