# Research: sources/mold/third-party/mimalloc/test/testhelper.h

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/testhelper.h`
Purpose: tiny shared test harness for mimalloc C tests.

Important symbols/configuration: global counters `ok` and `failed`; `CHECK_BODY` wraps a single-pass `for` loop to provide scoped `result`; `print_test_summary()` returns the failure count for direct use as `main`’s exit code.

Dependencies/integration: used by `test-api.c` and `test-api-fill.c`.

Risks/study notes: globals make it process-local and non-thread-safe, but that is fine for these standalone tests; the macro style is compact but non-obvious on first read.
