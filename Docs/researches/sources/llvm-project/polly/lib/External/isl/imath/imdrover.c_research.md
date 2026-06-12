# Research: sources/llvm-project/polly/lib/External/isl/imath/imdrover.c

## Purpose
`imdrover.c` is the execution engine for imath's table-driven test cases. It parses already-tokenized `testspec_t` inputs, converts field strings into integer or rational registers, invokes the appropriate imath API, and compares outputs against expected values.

## Important APIs and Data Structures
The file owns global integer and rational register arrays (`g_zreg`, `g_qreg`), binary scratch buffers, `imath_errno`, and `imath_errmsg`. It implements all `test_*` functions declared in `imdrover.h`, including integer arithmetic tests, binary conversion tests, rational arithmetic tests, decimal conversion tests, and primality tests. Helper APIs include `read_int_value`, `read_rat_value`, `read_long`, `parse_int_values`, `parse_rat_values`, `parse_result_code`, and `parse_binary`.

## Control Flow
`init_testing` initializes registers once and registers cleanup with `atexit`; `reset_registers` zeroes them. Each test handler parses fields, invokes a specific imath or imrat API, checks the returned `mp_result` through macros, and compares computed outputs. Integer tests cover arithmetic, comparison, conversion, and number theory; rational tests mirror arithmetic and formatting; binary tests parse dotted byte strings into scratch buffers.

## Dependencies
It depends on `imath.h`, `imdrover.h`, `imrat.h`, `iprime.h`, and `trim_line` from `imtest.c`. Standard dependencies include assert, limits, stdlib, and string.

## Integration Points
`imtest.c` dispatches parsed `.tc` lines to these handlers through the `g_tests` table. The `.tc` files are not in this work item, but the driver code clearly expects test lines of the form `code:inputs:outputs`.

## Risks
The driver uses global mutable registers and scratch buffers, so it is not thread-safe. It relies on `assert` for initialization and cleanup assumptions. Some duplicated declarations and local variable duplication are present in the source text. Expected result codes are encoded in output fields with `$...`, so malformed test vectors can cause false broken-test reports rather than API failures.

## Test and Build Signals
This file is itself test infrastructure. It must be linked with `imtest.c`, `imath.c`, `imrat.c`, and `iprime.c`. Successful runs print per-case `OK`, failure, or result-code lines and a summary from `imtest.c`.
