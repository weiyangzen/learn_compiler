# Research: sources/perfetto/tools/git_update_all.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_update_all.py`
Purpose: merge each configured parent into every branch in all stacks, in topological order. Important symbols are `topological_sort_branches`, worktree-aware merge handling via `-C`, and restoration of the original checked-out branch. Dependencies are git utilities and correct branch-parent graph config. Integration role: bulk stack maintenance tool for bringing all branches forward after parent updates. Risks: destructive in the sense of mass merges/conflicts, though it stops on failures; cycle detection is delegated to `topological_sort_branches`, and conflict recovery is manual.
