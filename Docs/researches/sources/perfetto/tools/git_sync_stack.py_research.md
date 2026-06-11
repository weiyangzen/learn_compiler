# Research: sources/perfetto/tools/git_sync_stack.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/git_sync_stack.py`
Purpose: push an entire branch stack and synchronize corresponding GitHub PR bases. Important symbols are `get_stack_branches_ordered`, `get_existing_pr_info`, `get_upstream_branch_name`, git push options (`--force-with-lease`, `--no-verify`), and `gh` API calls for PR create/update. Dependencies are local git utilities plus the external GitHub CLI. Integration role: automation layer connecting local stacked-branch metadata to remote tracking branches and PR chains. Risks: this is operationally heavy and depends on `gh`, upstream config, and remote naming conventions; PR base derivation from parent upstreams is useful but easy to misconfigure.
