# Research: sources/perfetto/python/tools/git_utils.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/git_utils.py`
Purpose: helper library for Git-branch stack/parent analysis and command execution.

Important symbols/configuration: `run_command`/`run_git_command` standardize subprocess execution and locale. Branch helpers derive current branch, configured parent, children, upstream base name, ancestor/descendant sets, stack order, worktree mappings, and a parent-before-child topological sort.

Dependencies/integration: pure Git CLI wrapper library; likely reused by higher-level repo workflows.

Risks/study notes: many failure paths call `sys.exit`, so this behaves more like a script utility than a fully reusable library. Parent linkage is based on custom `branch.<name>.parent` config, not Git ancestry.
