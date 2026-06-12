# Research: sources/llvm-project/openmp/runtime/test/affinity/format/fields_modifiers.c

## Purpose
This test validates width, zero-padding, and left/right justification modifiers for affinity-format thread-number fields.

## Important APIs/data structures
It uses `omp_set_affinity_format`, `omp_capture_affinity`, a threadprivate buffer `buf`, and the `check` macro. It exercises long and short forms of `%{thread_num}` and `%n` with modifiers `%5`, `%.12`, `%018`, and `%0.8`.

## Control flow
Each helper sets one pair of equivalent formats, launches eight threads, captures the thread number string, checks the reported required length, and verifies expected padding characters and digit position. `main` runs all four modifier checks.

## Dependencies
It depends on OpenMP affinity-format support and threadprivate storage for the capture buffer.

## Integration points
The test guards public formatting semantics that mirror printf-like field width and padding behavior for the affinity-format mini-language.

## Risks
The test only uses single-digit thread ids, so it does not validate multi-digit alignment. It assumes exact returned length and no unexpected null/spacing behavior.

## Test/build signals
The lit command `%libomp-compile-and-run` succeeds only if all modifier checks pass without invoking the failure macro.
