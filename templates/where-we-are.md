# Where we are

Copy the body below for a new status issue. The first heading above is the issue title, not part of its body. Replace every `<...>` placeholder; choose applicable alternatives and remove instructions before publication. Keep the two overview markers literal. Adopt existing issues according to the publication guide.

```markdown
<!-- github-roadmap:record v1 kind=status id=status -->
<!-- github-roadmap:managed:start -->
**Project:** <name and one-sentence user outcome>
**Complete roadmap:** <issue URL>
**Current usable release or artifact:** <verified link, or “Unknown — not verified”>

## Right now

<Short description of what actually works, current work state, and evidence limitations.>

**Progress:** <X of Y approved deliverable tasks done, or “Not calculated — incomplete inventory”>

| Priority | Work | State | Next action |
|---|---|---|---|
| <established priority> | <task issue link> | <work state; evidence state> | <concrete action> |

## Blockers and decisions

<Linked blockers, paused work and decisions needed; write “None known” if appropriate.>

## Next

<Up to three ordered next actions, each linked to its task. No invented deadlines.>

## Evidence and limits

<Links supporting material claims, verification environment, proposed scope and inspection gaps.>

Last substantive update: <UTC date/time> · Baseline: <commit permalink or “Empty repository”>
<!-- github-roadmap:managed:end -->
```

Use at most five priority rows. Prefer a brief current summary over an activity log. If no usable release is established, say so; do not fill the release field with the newest tag merely because it exists.
