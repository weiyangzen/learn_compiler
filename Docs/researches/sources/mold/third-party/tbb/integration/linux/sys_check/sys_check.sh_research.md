# Research: sources/mold/third-party/tbb/integration/linux/sys_check/sys_check.sh

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/linux/sys_check/sys_check.sh`
- Purpose: thin Linux system-check entrypoint that delegates to `common.sh`.
- Important symbols/configuration: computes `LOC` from `BASH_SOURCE[0]`, then `source`s `../../../common.sh`, sets `ERRORSTATE=0`, returns it.
- Dependencies/integration role: effectively a wrapper around shared integration checks.
- Risks/study notes: despite `#!/bin/sh`, it uses Bash-only `BASH_SOURCE` and `source`; top-level `return` also assumes sourced/Bash-like execution, so portability is weak.
