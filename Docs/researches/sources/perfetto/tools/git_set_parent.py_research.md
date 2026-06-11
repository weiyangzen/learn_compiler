# Research: sources/perfetto/tools/git_set_parent.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_set_parent.py`
Purpose: set the parent-branch config for a target branch. Important checks verify target discovery, ensure `parent_branch` exists locally or is a recognized mainline branch, then write `branch.<target>.parent`. Dependencies are git utilities and `MAINLINE_BRANCHES`. Integration role: lowest-level mutator for the custom branch-stack metadata. Risk: no cycle detection is done here, so invalid parent graphs can still be created.
