# Research: sources/llvm-project/openmp/runtime/test/affinity/format/api.c

## Purpose
This test validates basic affinity-format API behavior, including setting, getting, capture output, truncation, and display output for short field names.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_get_affinity_format`, `omp_capture_affinity`, `omp_display_affinity`, `omp_get_level`, `omp_get_thread_num`, `omp_get_num_threads`, and `omp_get_ancestor_thread_num`.

## Control flow
The program installs a format containing level, thread number, team size, and ancestor thread number. In a four-thread parallel region it captures the format, compares it to an expected `snprintf` string, checks the returned required length, then checks truncation with a smaller buffer. It later displays affinity so `check.py` can match emitted lines.

## Dependencies
It depends on OpenMP affinity-format support and the local Python checker. It is independent of a particular hardware affinity topology because it focuses on logical OpenMP field values.

## Integration points
The file exercises the public API surface used by applications to programmatically retrieve and display affinity-format strings.

## Risks
The expected string construction must stay synchronized with runtime formatting semantics and return-value conventions. Any API change around null termination or required-size reporting can break the test.

## Test/build signals
Lit runs the compiled test and pipes display output to `check.py` using `CHECK` lines from the source. Internal mismatches call `exit(1)` through the `check` macro.
