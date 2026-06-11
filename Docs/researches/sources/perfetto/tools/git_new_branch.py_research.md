# Research: sources/perfetto/tools/git_new_branch.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_new_branch.py`
Purpose: create a new branch and record its parent branch in git config. Important symbols are CLI options `--parent` and `--current-parent`, default parent `origin/main`, and two git commands: branch creation plus `branch.<name>.parent` config. Dependencies are git utils and current-branch discovery. Integration role: entrypoint for maintaining the custom stacked-branch metadata used by the other git tools. Risk: it assumes `origin/main` is always the desired default and performs no validation beyond mutual exclusivity of parent options.
