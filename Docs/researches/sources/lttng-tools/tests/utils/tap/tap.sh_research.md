# Research: sources/lttng-tools/tests/utils/tap/tap.sh

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/tap/tap.sh`
Purpose: Bash TAP helper library for shell tests.

Important symbols/configuration: plan functions (`plan_tests`, `plan_no_plan`, `plan_skip_all`), assertions (`ok`, `okx`, `is`, `isnt`, `like`, `unlike`, `pass`, `fail`), skip/TODO/diag helpers, timing via compiled `clock`, and `_exit` trap-based finalization. `missing_platform_requirement()` maps environment policy to skip-all or bailout.

Dependencies/integration: consumed by bash tests; mirrors semantics of the C and Python TAP emitters and shares `LTTNG_TESTS_TAP_AUTOTIME`.

Risks: option parsing appears buggy (`case $_opt` instead of `$opt`), though this path may be unused; `pass()` calls `ok 0` and `fail()` calls `ok 1`, matching this file’s convention where nonzero means failure, but it is easy to misread; `_cleanup()` diagnostics have awkward plural handling.

Study notes: this is mostly compatibility glue, but timing output and exit accounting are important for matching the driver’s TAP expectations.
