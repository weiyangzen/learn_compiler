# Research: sources/perfetto/tools/sync_android_to_github.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/sync_android_to_github.py`
- Purpose: interactive automation for porting non-public mainline commits to GitHub as stacked cherry-pick PRs, tracking progress via git notes.
- Important symbols/config: remotes `origin` and `goog`; branch prefix `dev/`; git notes ref `refs/notes/commits`; `run_command()` centralizes dry-run, env injection, and error reporting; `main_loop()` performs commit selection, branch creation, cherry-pick, push, PR creation, and note update.
- Dependencies/integration: requires `git`, `gh`, authenticated GitHub CLI, both remotes configured, and git notes fetch/push support; PR bases chain off the previous created GitHub branch.
- Risks/study notes: this is highly operational and stateful; interactive conflict recovery can leave partial branches/notes; filtering skips commits already having a note, not commits already present by other means; script forcibly returns to original branch in `finally`, which helps but does not undo created branches/PRs.
