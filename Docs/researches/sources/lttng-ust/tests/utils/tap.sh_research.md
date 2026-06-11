# Research: sources/lttng-ust/tests/utils/tap.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tests/utils/tap.sh`
- Purpose: Bash TAP helper library mirroring the C TAP library for shell-based tests.
- Important symbols: planning functions `plan_no_plan`, `plan_skip_all`, `plan_tests`; assertions `ok`, `okx`, `is`, `isnt`, `like`, `unlike`, `pass`, `fail`; lifecycle `_cleanup`, `_exit_status`, `_exit`; TODO mode uses global `TODO`.
- Dependencies/integration: intended to be sourced; installs `trap _exit EXIT`; uses Bash-only features like `[[ ]]`, `${PIPESTATUS[@]}`, `caller`, regex matching, and `${var//.../...}` substitution.
- Risks/study notes: there is a visible option-parsing bug using `$_opt` inside `getopts` while the variable declared is `opt`; `pass`/`fail` invert into `ok 0`/`ok 1` because this library treats shell exit code `0` as success; state is entirely global.
