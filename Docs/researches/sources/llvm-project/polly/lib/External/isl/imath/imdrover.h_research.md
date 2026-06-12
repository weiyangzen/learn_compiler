# Research: sources/llvm-project/polly/lib/External/isl/imath/imdrover.h

## Purpose
`imdrover.h` declares the shared test-driver contract between `imtest.c` and `imdrover.c`. It defines how parsed test cases are represented and lists all handler entry points.

## Important APIs and Data Structures
The key structure is `testspec_t`, containing source line/file, test code, input count and strings, and output count and strings. `test_f` is the handler function pointer type. The header declares `init_testing`, `reset_registers`, integer test handlers, rational test handlers, and `test_is_prime`.

## Control Flow
The header has no runtime logic. Its function declarations define the dispatch surface used by `imtest.c`'s test table.

## Dependencies
It includes `<stdbool.h>` and `<stdio.h>` for handler return values and output streams. It does not include imath headers directly because the handler interface only exposes parsed strings and `FILE *`.

## Integration Points
`imtest.c` includes this header to build the `g_tests` dispatch table. `imdrover.c` includes it to define handlers matching the declared prototypes.

## Risks
The header contains a duplicate `test_qdiv` declaration. The generic `char **` field model leaves parsing and validation to handlers, so input shape errors are runtime issues rather than type errors.

## Test and Build Signals
Compilation of `imtest.c` and `imdrover.c` is the primary signal. A mismatch in handler signatures or missing implementations will fail at compile or link time.
