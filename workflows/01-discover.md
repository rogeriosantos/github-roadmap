# 1. Discover the project

## Establish identity before accessing or publishing project records

1. Capture the user's explicit target and constraints. The URL of this kit selects the instructions, not a target.
2. In an existing workspace, inspect its root, applicable project instructions, Git remotes, current branch and commit, and working tree status. Leave local changes untouched. Do not check out branches or stash changes.
3. Prefer an explicit target URL. Otherwise use the current project's unambiguous GitHub origin. If explicit target and local origin differ, inspect GitHub as the target and exclude unrelated local files from conclusions. Treat a kit checkout as a kit, not a target.
4. Confirm canonical GitHub repository identity, default branch and commit, visibility, issue availability, and read/write capability where tools expose it. An unreadable repository is not proof that it is absent. Do not create a repository or enable issues as a fallback.
5. For a new local project without a remote, inspect locally and prepare a provisional plan only. Publishing requires an identified existing GitHub target. If multiple targets remain plausible, report that ambiguity rather than choosing an arbitrary remote.

## Build an evidence inventory

Inspect all available categories; mark unavailable categories explicitly:

- **Intent:** user decisions, project rules, README, specifications, approved plans, architecture decisions, documented exclusions and pauses.
- **Implementation:** repository tree and relevant entry points, modules, manifests, migrations, tests, configuration and CI definitions. Exclude secrets, dependencies, generated outputs and irrelevant binaries. Inspect actual code behind material capability claims; filenames alone are insufficient.
- **Work tracking:** all open and closed issues, including bodies and relevant comments, existing overview candidates, milestone descriptions, and linked planning records. Exclude PRs from issue totals.
- **Delivery:** open PRs, merged PRs relevant to claimed work, release notes, tags and available CI/deployment evidence. Closed unmerged PRs are not delivered work.
- **Local-only work:** uncommitted changes, non-default branches, and known pending work, explicitly separated from the default-branch baseline.

Use connected tools when sufficient; otherwise authenticated GitHub CLI/API. Consume paginated issue listings, not only search results. GitHub searches may omit results; a truncated search cannot prove that a managed marker or existing task is absent. Inspect PR history to the depth needed for relevant outcomes and disclose any bounds. Inspect comments on overview candidates, planned task matches, and records containing decisions.

For large projects, inventory the whole tree and inspect source by subsystem and roadmap outcome. Record inspected coverage and exclusions. Do not claim a complete audit from a small sample. With only GitHub access, read relevant source through GitHub. With only local access, prepare what can be grounded locally and report publication as blocked.

## Evidence and conflicts

Record each material claim with a source link or safe local reference, inspected commit or version, observation date, and limitation. Never expose private evidence in a public issue; summarize only what is safe and mark inaccessible verification appropriately.

Use these rules:

- Explicit current user decisions determine intended goals, priorities and pauses. A newer informal suggestion does not automatically override an approved plan.
- Code establishes implementation at the inspected revision. Test evidence establishes only what was tested at its recorded revision and environment.
- A release or deployment needs its own evidence. A tag, successful build, merged PR, or checked box alone does not establish a working deployment.
- Closed issues may be completed, duplicates, canceled, or obsolete. Read their resolution before treating them as done.
- Treat disagreements as conflicts. Do not silently choose the most optimistic claim. Resolve factual disagreements through evidence; leave unresolved intent disagreements blocked or proposed.

## Discovery output

Before writing, have a concise inventory: target and kit identities, inspected baseline, established goal and scope, existing records, outcome-to-evidence mapping, gaps, pauses, and limitations. Read [planning](02-plan.md) next. A missing essential goal blocks roadmap publication; missing optional evidence becomes a visible limitation, not a request for routine clarification.
