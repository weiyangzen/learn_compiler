# Research: sources/valgrind/memcheck/tests/leak.h

## Purpose
- Shared declarations, macros, and helper contracts for the `leak` FreeBSD Memcheck test family.
- File type: C header; approximate size: 198 lines.

## Important APIs/Data Structures
- Headers: none visible in the source.
- Functions/entry points: none visible in the source.
- Macros/constants: `DECLARE_LEAK_COUNTERS`, `GET_INITIAL_LEAK_COUNTS`, `GET_FINAL_LEAK_COUNTS`, `PRINT_LEAK_COUNTS`, `CLEAR_CALLER_SAVED_REGS`.
- Data structures: none visible in the source.
- External APIs exercised: `VALGRIND_*`.

## Control Flow
- This header has no standalone runtime flow; consumers include it to share declarations, macros, or helper definitions.

## Dependencies
- Valgrind public client-request headers/macros.

## Integration Points
- shared Memcheck regression directory.
- shared leak-test allocation graph helpers.

## Risks
- main risk is diagnostic drift when libc, compiler, or Valgrind wrapper behavior changes.

## Test/Build Signals
- validated indirectly through sources that include this header.
- contains Valgrind client requests or runtime checks.
- emits stdout that may be compared against expected output.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
