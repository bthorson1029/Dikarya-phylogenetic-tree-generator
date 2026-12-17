<!-- claude-projects-attribution: {"github_login":"bthorson1029"} -->

## What

Protecting a job moves out of the Actions column into a narrow, icon-only first column, like a star or pin column:

- A **closed gold lock** means protected; an **open grey lock** means not. Clicking toggles it.
- **Unprotecting asks first** ("Unprotect this job? Clear All Jobs will then delete it."), since it makes the job deletable. Protecting is immediate.
- The lock beside the job name and the Protect button in Actions are removed, so the state is shown once. Actions now holds only the single action button.
- The header is a lock icon, labelled "Protected" for screen readers.

### Accessibility

- Each lock is a real `<button>` with `aria-pressed`, a stable accessible name ("Protect" plus the job name) and a tooltip saying what a click does.
- Reachable with Tab, with a visible focus ring.
- Light mode uses `journal-gold-ink` for the closed lock and gray-500 for the open one, so both icons meet 3:1 non-text contrast; dark mode uses `journal-gold` / gray-400.

![My Jobs before and after](https://raw.githubusercontent.com/bthorson1029/Dikarya-phylogenetic-tree-generator/media/my-jobs-clip/my-jobs-before-after.gif)

## Stacking

Stacked on #A_NUM (then #43, #41). **Merge #41, #43, #A_NUM, then this.** This PR's own change is the last commit, `app/templates/user_jobs.html` only; no route changes (it reuses `user.toggle_job_protection`).

## Testing

`python -m pytest` on Linux: 3096 passed, 3 failed, the same 3 that fail on `public-main` without this change. Reviewed on a local instance: protect, unprotect with confirm and cancel, keyboard focus.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
