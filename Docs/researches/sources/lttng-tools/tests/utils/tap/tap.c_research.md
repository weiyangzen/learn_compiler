# Research: sources/lttng-tools/tests/utils/tap/tap.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/tap/tap.c`
Purpose: C TAP library used by native test binaries.

Important symbols/configuration: global counters (`test_count`, `e_tests`, `failures`, `todo`, etc.); `_gen_result()` emits `ok`/`not ok`, escapes `#`, prints TODO directives, and appends YAML timing via `_output_test_time()`; `_tap_init()` sets unbuffered stdout and reads `LTTNG_TESTS_TAP_AUTOTIME`; planning helpers `plan_tests`, `plan_no_plan`, `plan_skip_all`; diagnostics `diag`, `diag_multiline`; skip/TODO helpers; `exit_status()` and `atexit` `_cleanup()` enforce plan accounting.

Dependencies/integration: depends on `tap.h`, `common/compat/time.hpp`, internal timing helpers, and optionally `pthread` for output locking.

Risks: global mutable state makes reuse within one process strictly single-test-suite; TODO accounting deliberately decrements failures, so misuse can mask real failures; `diag_multiline()` only emits complete newline-terminated segments, so a trailing partial line is ignored.

Study notes: timing blocks mimic the Python and shell TAP emitters, keeping result format consistent across languages.
