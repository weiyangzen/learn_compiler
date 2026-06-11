# Research: sources/lttng-ust/tests/utils/tap.c

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tests/utils/tap.c`
- Purpose: C TAP producer library for tests. Tracks plan state, test counts, failures, TODO/skip state, emits `ok`/`not ok` lines and diagnostics.
- Important symbols: global counters (`test_count`, `e_tests`, `failures`), plan APIs `plan_no_plan`, `plan_skip_all`, `plan_tests`, result emitter `_gen_result`, diagnostic helpers `diag`, `diag_multiline`, lifecycle hooks `_tap_init`, `_cleanup`, `exit_status`.
- Dependencies/integration: pairs with `tap.h`; optionally uses `pthread_mutex_t` for thread-safe output/counters; registers `_cleanup` with `atexit` and unbuffers `stdout` to preserve TAP ordering against `stderr`.
- Risks/study notes: much behavior is process-global, so mixed test suites in one process share state; TODO failures decrement `failures`; Windows stubs `flockfile`/`funlockfile`; `diag_multiline` only flushes complete newline-terminated lines.
