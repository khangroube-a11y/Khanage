# Khanage

## Team git and tickets
- **Owner:** `khangroube-a11y` does every merge to `main`. Repo: `khangroube-a11y/Khanage`.
- **Who am I:** at session start run `gh api user --jq .login`; that login is "me".
- **Daily start check:** `git fetch`, `git log main..origin/main --oneline`, `gh pr list --search "review-requested:@me"`, `gh issue list --assignee @me --state open`. Report in one short list: new work on main (pull), PRs waiting on me, my open tickets.
- **GitHub Issues is the only ticket list.** Every piece of work has a ticket; none → `gh issue create ... --assignee @me` before any code, plan or branch.
- **Only work on what is mine:** `gh issue view <n> --json assignees,labels`. Someone else's → stop and say who. Unassigned → `gh issue edit <n> --add-assignee @me` first.
- **Status labels:** `in-progress` → `on-staging` → closed by merge. `parked` = later, never deleted; to park add the label and a comment why.
- **Before suggesting work:** `git log main --oneline --grep "#<n>"` for each open ticket; close what is already merged.
- **A job = one branch = one PR.** Never commit to `main`. Helper branches start `<name>/`. Each commit names its ticket (`#42`).
- **PR:** `git fetch; git merge origin/main`, push, `gh pr create --reviewer khangroube-a11y --assignee khangroube-a11y`, body has one `Closes #<n>` per ticket and a "how to check it" list. Draft early (`--draft`) if over a week.
- **Only the owner merges.** On a helper's PC Claude never merges, never pushes `main`, never closes someone else's ticket.
- **Stay in your lane:** check `gh pr list` for open PRs touching the same files before editing.
- **No secrets** in the repo, commits, tickets or PRs.
- **Name tickets in words** when talking to people: "#42 (login page timeout)", never "#42" alone.
