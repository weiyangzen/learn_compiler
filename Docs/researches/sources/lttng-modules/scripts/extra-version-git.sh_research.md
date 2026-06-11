# Research: sources/lttng-modules/scripts/extra-version-git.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/extra-version-git.sh`
Purpose: computes an extra version suffix from Git metadata. Important logic: if `git` exists and `.git` is readable, uses `git describe --tags --dirty`; returns `0` when HEAD is exactly on a clean `v*` tag, otherwise returns the describe string. Dependencies/integration: ties module version strings to repo state for non-release builds. Risks/study notes: `test -r "${TOP_LTTNG_MODULES_DIR}/.git"` only checks readability, so unusual Git layouts or worktrees may behave unexpectedly.
