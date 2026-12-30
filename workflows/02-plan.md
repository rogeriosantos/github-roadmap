# 2. Build the roadmap and tasks

## Establish scope

Convert the established plan into ordered phases with user-visible outcomes. Preserve known exclusions and paused work. For a project with an explicit goal but no detailed plan, derive a proposed delivery sequence from that goal and the inspected architecture; clearly mark unapproved phases as proposed. Do not add product features simply because they are common in other projects.

When scope is proposed, the roadmap may publish it as proposed, but do not create executable task issues for that unapproved expansion. Cover all established approved work with task issues. State what decision is needed before expanding them. An invocation to organize work does not approve speculative scope or authorize implementation.

For an empty project with a supplied approved plan, decompose the plan directly. For an empty project without any goal, stop roadmap publication and report the missing goal. A generic product roadmap is not a valid substitute.

## Map outcomes to work

For each approved outcome:

1. Find existing tasks and completion evidence. Reuse an issue only after checking its actual scope and resolution, not just its title.
2. Identify missing independently verifiable work. Include integration, data migration, documentation, accessibility, verification, release and rollback preparation only where the project's delivery needs them.
3. Create one task per deliverable outcome. Put small implementation steps and checks inside it. Avoid both one issue for an entire product and one issue per trivial edit.
4. Record the parent phase/outcome and dependencies. Use actual issue links after publication; never invent future issue numbers. If an existing task covers multiple outcomes, link it from each and count it once.
5. Give near-term tasks sufficient context and concrete acceptance criteria to begin work without routine questions. Later tasks still need a clear outcome, dependencies and verifiable acceptance criteria; refine implementation detail when they become next.

Every approved outcome needs at least one linked task, existing record or completion artifact. Completed historical work does not need newly manufactured closed issues. Cross-cutting work has its own explicit roadmap group. Do not create task issues for suggestions that are outside established scope.

For UI tasks, include the user's job, primary action, rendered desktop/mobile review with realistic content, supported themes, real workflow checks, accessibility and functional validation. Require independent screenshot-based design criticism for substantial UI work when available; report its absence accurately. Avoid prescribing side drawers or slide-over panels; follow stricter project rules.

## Describe state precisely

Use two separate dimensions so progress cannot hide evidence gaps:

| Dimension | Values and meaning |
|---|---|
| Work state | `proposed`, `planned`, `in progress`, `blocked`, `paused`, `done`, `canceled` |
| Evidence state | `unknown`, `implemented`, `verified`, `released` |

`done` means the task's acceptance criteria are satisfied with evidence. Implementation tasks need not be released unless their criteria require it. A release task does need release evidence. `verified` describes the recorded checks and environment, never an unlimited guarantee. For non-software work, use the relevant artifact as implementation evidence; use `released` only if distribution is part of the task.

Keep GitHub open/closed state distinct from these dimensions. Do not automatically close issues. A closed issue lacking adequate evidence is not silently reopened or counted done: show a state/evidence mismatch. Paused and blocked work remains visible and does not become active merely because an agent resumes.

## Roll up without misleading totals

- Status must agree across overview pages and task records. One current release reference, drawn from the same evidence, must be used everywhere.
- For an approved phase, derive work state from its required outcomes: all satisfied means `done`; otherwise show `in progress` if any active work exists, then `blocked` if an unresolved blocker prevents the next work, then `paused` if the remaining work is explicitly paused, otherwise `planned`. Keep mixed blockers and pauses visible in the phase details. A proposed phase remains `proposed`. Do not assign a phase-wide evidence state stronger than the evidence for all its claimed completed outcomes; describe mixed evidence explicitly.
- Show counts as `X of Y approved deliverable tasks done`, counting distinct leaf task issues once. Exclude overview issues, grouping/epic issues, proposals and canceled work; include paused and blocked approved tasks in Y. Identify grouping issues explicitly and follow their leaf task links.
- If a task lacks evidence, keep it out of X. Never use raw closed-issue count as completion.
- Counts measure task completion, not effort or overall product percentage. Omit totals when the inventory is incomplete and state why.
- Keep the status page to a short summary, up to five current priorities, next actions, blockers and decisions. Detailed history belongs in task issues and linked records.
- Use timestamps only when substantive managed content or its evidence changes. No-op runs report their check time in the conversation without touching GitHub.

Finish by constructing the proposed change set: adopted records, creates, managed-section updates, conflicts, and deferred proposals. Continue to [publication](03-publish.md).
