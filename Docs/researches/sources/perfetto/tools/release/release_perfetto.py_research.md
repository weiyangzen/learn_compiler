# Research: sources/perfetto/tools/release/release_perfetto.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/release/release_perfetto.py`
- Purpose: interactive release runbook for Perfetto SDK releases: branch setup, tag creation, GitHub artifact packaging, and prebuilts roll.
- Important symbols/config: version parsing via `v(\d+)\.(\d+)`; `create_major_release` vs `create_minor_release`; helpers `run_cmd`, `run_cmd_output`, `confirm`, `prompt`; release branch naming is `releases/v<major>.x`.
- Dependencies/integration: shells out to git, `tools/ninja`, built `perfetto --version`, `tools/release/package-github-release-artifacts`, and `tools/release/roll-prebuilts`; many steps remain manual confirmations.
- Risks/study notes: highly stateful and branch-mutating; no rollback; assumes repository-specific infra and exact artifact count “12”; remote tag/branch existence only warns, so reruns can proceed in partially completed states.
