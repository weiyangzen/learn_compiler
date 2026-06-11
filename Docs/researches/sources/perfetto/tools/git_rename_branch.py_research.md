# Research: sources/perfetto/tools/git_rename_branch.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_rename_branch.py`
Purpose: rename a local branch and update parent config on its child branches. Important flow validates old/new names, gathers children via `get_branch_children`, performs `git branch -m`, then rewrites each child’s `branch.<child>.parent`. Dependencies are local git utilities. Integration role: preserves stack metadata consistency during renames. Risk: it updates only local config and assumes child relationships are complete in local branch metadata.
