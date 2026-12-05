# Delegation briefs and handoffs

The generic contract for what the coordinator passes to a builder or reviewer. Repository specifics (test commands, domain checklists, required gates) belong in the repository's own instructions and adapter; do not copy them here, and do not copy this contract into a repository.

A short brief reduces context. It never replaces repository instructions or security rules: those still load and bind, and the agent retrieves any file it needs.

## Builder brief

Pass paths and decisions, not file contents or conversation history.

1. **Goal and slice**: one bounded slice, and what is out of scope.
2. **Acceptance criteria**: numbered, or the spec path and the section that holds them.
3. **Where**: worktree, branch, base commit.
4. **Starting points**: the few relevant files, interfaces and analogous implementations.
5. **Recorded decisions**: owner and plan decisions that constrain the work, or the file that records them.
6. **Checks**: the repository's focused test command or change-to-test map, and the checks that are mandatory for this change.
7. **Return**: commit, changed files, tests with results, decisions, risks.

Split a slice into separate assignments when its parts can be handed over through a stable contract, such as an API change and the screens that use it.

## Builder handoff

When the remaining work will not fit comfortably in the assignment (turn budget, or a large amount of material already read), stop at a coherent point and return `PARTIAL` with:

- the last commit (or the uncommitted files);
- done, and not done, against the acceptance criteria;
- contracts and decisions the next builder must keep;
- failing checks with their command and first error;
- the next concrete step.

The coordinator starts a fresh builder with the original brief plus this handoff. `PARTIAL` is not a pass.

## Reviewer brief

1. **Exact range**: worktree and `<base sha>..<head sha>`. A reviewer reports which range it read.
2. **Acceptance criteria and recorded decisions** (paths).
3. **Lane**: which other passes review the same range (security, migration safety), so the reviewer does not walk their checklists again. It still reports any serious defect it notices outside its lane. With no other pass named, every dimension is its own.
4. Do not pass expected findings or the builder's self-assessment.

Reviewers report every Critical, High and Medium finding, and at most five Low findings, one line each.
