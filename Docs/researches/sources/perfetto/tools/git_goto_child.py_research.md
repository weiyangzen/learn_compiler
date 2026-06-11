# Research: sources/perfetto/tools/git_goto_child.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_goto_child.py`
Purpose: stacked-branch helper that checks out a child branch of a target branch. Important symbols are git-utils imports `get_current_branch`, `get_branch_children`, `get_all_branches`, and interactive disambiguation when multiple children exist. Dependencies are local `python.tools.git_utils` and git CLI. Integration role: developer workflow tooling for branch stacks. Risks: interactive prompting makes automation awkward, and it assumes the parent/child relation is fully encoded in git config discoverable by `git_utils`.
