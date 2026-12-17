<!-- claude-projects-attribution: {"github_login":"bthorson1029"} -->

## What

The Status and View Tree buttons sat side by side and did overlapping jobs. Each row now has **one** action button that follows the job:

- **Completed** jobs show **View Tree**.
- **Queued, running and failed** jobs show **Status**.

The button keeps a fixed minimum width either way, so the buttons line up on every row. For a completed job, the status page and log downloads stay one click away through the viewer's Run details.

![My Jobs before and after](https://raw.githubusercontent.com/bthorson1029/Dikarya-phylogenetic-tree-generator/media/my-jobs-clip/my-jobs-before-after.gif)

The clip shows the whole My Jobs stack (#41, #43, this PR and the lock column PR that follows).

## Stacking

Stacked on #43 (which is on #41). **Merge #41, then #43, then this.** Until those merge, this PR's diff also shows their commits; this PR's own change is the last commit, `app/templates/user_jobs.html` only.

## Testing

`python -m pytest` on Linux: 3096 passed, 3 failed. The 3 failures (`PreAuthRateLimitTests` broken-backend, 2 observability missing-route throttle tests) also fail on `public-main` without this change. Reviewed on a local instance with realistic sample jobs in every state.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
