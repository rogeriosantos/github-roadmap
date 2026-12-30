# Task issue

Title: a concrete outcome in the project's established planning language. Copy the body below; replace every placeholder, including the identity slug. Omit irrelevant implementation steps rather than inventing project details. Later-phase tasks may defer technical details explicitly, but must retain clear acceptance criteria.

```markdown
<!-- github-roadmap:record v1 kind=task id=task-<stable-slug> -->
<!-- github-roadmap:managed:start -->
**Roadmap:** <roadmap issue URL and phase/outcome identifier>
**Work state:** <planned, in progress, blocked, paused, done, or canceled>
**Evidence state:** <unknown, implemented, verified, or released>
**Dependencies:** <issue links, or none>

## Outcome

<What changes for the user or project, and why it is needed.>

## Context and boundaries

<Relevant architecture/plan links, constraints, exclusions and safe code references.>

## Steps

- [ ] <Concrete implementation or preparation step>
- [ ] <Integration/documentation step when necessary>
- [ ] <Required verification>

## Acceptance criteria

- [ ] <Observable behavior or artifact that establishes success>
- [ ] <Relevant failure or edge-case behavior>

## Verification and delivery evidence

<Expected verification now; actual results with links, revision, date and environment when available. Say “Not yet verified” until evidence exists. Separate implementation, verification and release.>

## Blockers and decisions

<Unresolved dependencies, user pauses, important assumptions or decisions; otherwise “None known.”>
<!-- github-roadmap:managed:end -->
```

A checked step is not sufficient proof that the task is done. All acceptance criteria need supporting evidence appropriate to the task. For release work, include release checks and recovery criteria. For UI work, include the design and workflow checks required in the planning guide and target project rules.
