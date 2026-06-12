# Research: sources/llvm-project/openmp/runtime/test/affinity/format/api2.c

## Purpose
This test extends affinity-format API coverage by checking both the current global format and an explicit per-call format argument.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_capture_affinity` with `NULL` and with `second_format`, `omp_display_affinity` with `NULL` and explicit format, and OpenMP introspection APIs for level, thread number, team size, and ancestor thread.

## Control flow
The program sets a compact default format and defines a verbose alternate format. In a four-thread parallel region, each thread captures the default output, verifies exact content and required length, verifies truncation, then repeats those checks with the explicit alternate format. A second parallel region emits display lines for both formats for regex validation.

## Dependencies
It depends on the same OpenMP affinity-format APIs as `api.c`, plus the local `check.py` output checker.

## Integration points
This test guards the distinction between global format state and call-local format overrides, which is important for applications that need temporary formatting without mutating global runtime state.

## Risks
The test assumes deterministic formatting for numeric OpenMP fields and strict `snprintf`-like length behavior. It does not validate affinity-set formatting.

## Test/build signals
The lit command compiles and runs the test, then matches output lines for both compact and verbose formats with `check.py`.
