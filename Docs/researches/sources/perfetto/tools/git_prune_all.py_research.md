# Research: sources/perfetto/tools/git_prune_all.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_prune_all.py`
Purpose: prune local stacked branches that are identical to their effective parent and reparent surviving children. Important symbols are `topological_sort_branches`, `remap`, `branches_to_prune`, worktree handling, and `--dry-run`. Dependencies are git utilities for branch graphs, worktrees, and mainline branch recognition. Integration role: higher-risk maintenance tool for collapsing redundant stack branches while preserving config relationships. Risks: logic is careful but still operationally sensitive because it mutates config, worktrees, checkouts, and deletes branches; correctness depends heavily on `git_utils` graph functions and `git diff --quiet` as the equivalence test.
