# Research: sources/mold/third-party/tbb/integration/linux/oneapi/vars.sh

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/linux/oneapi/vars.sh`
- Purpose: minimal oneAPI-specific bridge that sets `TBBROOT` from `ONEAPI_ROOT`.
- Important symbols/configuration: requires `SETVARS_CALL` and `ONEAPI_ROOT`; returns `255`/`254` on missing prerequisites.
- Dependencies/integration role: intended to be sourced only from Intel `setvars.sh`, not used standalone.
- Risks/study notes: does not set library/include path variables itself; correctness depends on broader oneAPI environment already being established.
