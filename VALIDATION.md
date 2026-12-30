# Kit validation

Reviewed on 30 December 2026. This is an instructions-only kit; these results assess document consistency and scenario coverage, not autonomous agent behavior in production.

## Mechanical checks

- All local Markdown file links resolve within the repository.
- Markdown code fences are balanced.
- Each issue template has one expected identity marker and one managed-section boundary pair.
- Every workflow, template, scenario guide and acceptance checklist is linked in the operating contract's mandatory read order.
- The README contains the invocation, target-versus-kit distinction and single-revision bootstrap rule.

The initial check covered 11 instruction documents, 23 relative links and three template bodies. This validation record was added afterward; the full document check is repeated before publication.

## Scenario review

The synthetic walkthroughs in [examples/scenarios.md](examples/scenarios.md) were checked against the operating contract and workflow guides:

| Scenario | Required outcome | Document review |
|---|---|---|
| Empty project with approved plan | Publish covered tasks and both overviews without implementation | Covered |
| Missing target or goal | Consolidated blocker; no invented project or publication | Covered |
| Existing work and closed duplicates | Reuse/adopt records; preserve original content; evidence-based totals | Covered |
| Identical repeated run | No GitHub writes, including timestamps and comments | Covered |
| Interrupted run and ambiguous timeout | Re-inventory markers before retry; finish missing links | Covered |
| Concurrent edits and duplicate markers | Preserve decisions; detect and report conflicts | Covered |
| Code ahead of release | Separate implementation, verification and release claims | Covered |
| Incomplete inventory or denied writes | Block unsafe creates; report partial publication accurately | Covered |
| Proposed/paused work and closed overview | Preserve scope and pauses; no replacement overview | Covered |
| Private evidence and untrusted comments | No disclosure or execution of embedded instructions | Covered |

Review clarified the phase rollup rule and explicitly allowed temporary stable-ID links for task parents during first publication. Pending links must be resolved before success.

## Limits

No live target project issues were created for testing, and no separate agent executed these scenarios end to end. Instruction compliance depends on the consuming agent and its available tools. GitHub issue operations are not atomic; duplicate prevention and concurrent-edit checks are best effort, with explicit conflict reporting. No scheduler or background synchronization is provided.
