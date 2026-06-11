# Research: sources/perfetto/tools/git_update_stack.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/git_update_stack.py`
- Purpose: CLI to update a branch “stack segment” by merging each branch’s recorded parent into the branch, walking parent-first over `target + ancestors + descendants`.
- Important symbols: `get_stack_branches_ordered(...)` determines merge order; `get_branch_parent(...)` finds merge source; `get_worktree_branches()` decides whether to merge inside a linked worktree or by `git checkout`; `MAINLINE_BRANCHES` bounds stack discovery.
- Dependencies/integration: thin orchestration over `python.tools.git_utils`; relies on `run_git_command` raising `SystemExit` for merge failures and on local branch metadata being available.
- Risks/study notes: branch switching is stateful and only partially restored on failure; merges are real non-dry-run operations; unused imports (`Set`, `Deque`, `deque`) suggest earlier traversal logic was simplified; conflict handling differs slightly between worktree and non-worktree paths.
