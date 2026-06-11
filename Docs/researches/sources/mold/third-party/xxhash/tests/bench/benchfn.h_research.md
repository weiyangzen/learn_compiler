# Research: sources/mold/third-party/xxhash/tests/bench/benchfn.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/benchfn.h`
Purpose: public API for the generic benchmark harness. Important symbols: `BMK_runTime_t`, opaque-ish `BMK_runOutcome_t`, callback types (`BMK_benchFn_t`, `BMK_initFn_t`, `BMK_errorFn_t`), `BMK_benchParams_t`, timed-state helpers including stack shell `BMK_timedFnState_shell`. Integration role: contract used by both benchmark core and display/wrapper code. Risks/study notes: structure members are documented as opaque despite being exposed for stack allocation; callers must honor that convention.
