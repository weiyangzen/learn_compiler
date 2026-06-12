# Research: sources/llvm-project/openmp/runtime/test/affinity/format/fields_values.c

## Purpose
This test verifies that affinity-format field values match corresponding OpenMP and process APIs.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_capture_affinity`, `omp_get_level`, `omp_get_num_threads`, `omp_get_ancestor_thread_num`, `getpid` or `_getpid`, hostname APIs, and undefined field spellings `%{foobar}` and `%X`.

## Control flow
Helper functions capture either an integer or string from the current affinity format. `check_integer` runs a format pair inside nested parallel regions and compares captured integers to callback API values. Specific checks cover nesting level, team size, ancestor thread number, process id, host name, and undefined fields. `main` enables nested parallelism and runs all enabled checks.

## Dependencies
The test depends on OpenMP affinity-format APIs and platform-specific process/hostname functions. Windows uses `GetComputerNameA`; non-Windows uses `gethostname`.

## Integration points
It links the runtime's formatter field expansion to authoritative OpenMP runtime state and OS process identity.

## Risks
The `check_thread_num` helper exists but is not called, so `%n` value coverage is absent in this file. The native thread id check is commented out. Hostname comparisons can be sensitive to truncation or platform naming behavior.

## Test/build signals
`%libomp-compile-and-run` must complete without `check` failures. No external output matcher is needed.
