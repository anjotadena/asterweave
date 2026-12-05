---
name: review
description: Run independent staff-engineering and security reviews over the complete diff and affected consumers, then separate blocking defects from optional improvements.
argument-hint: "[base-branch|scope]"
model: opus
effort: high
---

# Review independently

Review `$ARGUMENTS` after implementation and verification.

1. Read complete touched files, diff, tests, acceptance evidence, downstream consumers of changed interfaces, the [context manifest](../../references/graph-contract.md#context-manifest) when present, and [repository adapter](../../references/repository-adapter.md). Resolve the `review` route, invoke configured project skills, and delegate the staff pass to its project agent or `asterweave:staff-reviewer` when no route exists.
2. Check correctness, architecture boundaries, authorization, security, data integrity, concurrency, error behavior, backward compatibility, performance, accessibility, observability, migrations, and maintainability.
3. Validate test quality and identify behavior not covered by unit/integration/runtime evidence.
4. Brief every reviewer as the [handoff contract](../../references/handoff-brief.md) describes: the exact `<base sha>..<head sha>`, and which other passes read the same range.

   Scale the security pass with risk. When the change touches authentication, authorization or permissions, tenant or object isolation, money or financial calculation, secrets, sensitive personal data, untrusted input parsing, or dependencies, delegate a separate pass to `asterweave:security-reviewer`; do not leak your expected findings. For other changes (presentation, copy, documentation, read-only reporting), the staff pass covers the security checklist; record `security-review` evidence that says so and why.
5. Verify every reported issue is real and introduced or exposed by this change.
6. Report every `Critical`, `High` and `Medium` finding with file/location, evidence, impact, recommended fix, and trade-off; at most five `Low` findings, one line each.
7. Mark Critical/High findings as graph blockers. Separate pre-existing issues and optional suggestions.
8. Return a verdict and `code-review` plus `security-review` evidence summaries.

After fixes, re-review only when the fix touches one of the high-risk areas in step 4 and is more than a small, contained change. For a small fix (one guard or handler, roughly under 100 changed lines), the coordinator reads the fix diff, confirms it addresses the finding, and records that in the evidence instead of starting a new review.

If no blocking findings exist, say so explicitly without inventing issues.
