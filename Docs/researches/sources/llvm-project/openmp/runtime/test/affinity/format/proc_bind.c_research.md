# Research: sources/llvm-project/openmp/runtime/test/affinity/format/proc_bind.c

## Purpose
This test validates that affinity display emits output as `proc_bind` policy changes among spread, close, and master/primary helpers.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_set_num_threads(8)`, `go_parallel_spread`, `go_parallel_close`, and `go_parallel_master` from `omp_testsuite.h`. The format includes `%A` for affinity.

## Control flow
The program sets eight threads, runs two spread helper regions, two close helper regions, and two master helper regions. Comments mark points where affinity is expected to change. Checks require three groups of eight output lines matching the configured format.

## Dependencies
It depends on `OMP_DISPLAY_AFFINITY=true`, an explicit `OMP_PLACES` list with alternating singleton and two-processor places, the `affinity` feature, and `check.py`.

## Integration points
The test exercises display output after runtime binding-policy transitions, tying `proc_bind` behavior to the formatter's `%A` field.

## Risks
The checks only require an `aff:` prefix, not exact affinity contents, so they catch output behavior but not precise binding. Master naming may follow OpenMP primary terminology changes elsewhere.

## Test/build signals
The lit run must produce three eight-line output groups accepted by `check.py` and exit successfully.
