# Research: sources/valgrind/none/tests/x86/x87trigOOR.c

## Purpose
This regression test checks out-of-range behavior for x87 trigonometric instructions `FSIN`, `FCOS`, `FSINCOS`, and `FPTAN`. It focuses on whether the x87 status word's C2 range flag is reported consistently around the documented `2^63` argument boundary.

## Important APIs/Data Structures
The central result container is `Res`, with fields `arg`, `st0`, `st1`, and `fpusw`. The code asserts exact field offsets because the inline assembly stores directly to fixed offsets from a `Res*`.

`do_fsin()`, `do_fcos()`, `do_fsincos()`, and `do_fptan()` each initialize the x87 unit with `finit`, push `pi`, load the test argument, execute the target instruction, store the x87 status word through `fstsw`, pop two stack slots into `st0` and `st1`, copy the status word into `fpusw`, and finish with another `finit`. `SHIFT_C2` identifies the C2 flag bit that indicates range reduction failure.

`try()` is the reporting helper. It calls one instruction wrapper, masks the status word down to C2 only, and prints the instruction name, input argument, two stored floating-point outputs, and masked status.

## Control Flow
`main()` defines `limit` as `9223372036854775808.0`, which is `2^63`. It stores instruction names and wrapper function pointers in parallel arrays, then loops over all four operations.

For each operation, it first tests ordinary in-range values `0.0`, `0.123`, `-0.456`, `37.0`, and `-53.0`. It then tests positive values at `0.9`, `0.999999`, `1.0`, `1.000001`, and `1.1` times `2^63`, followed by the corresponding negative values. Blank lines separate the groups and instruction sections for stable expected output.

## Dependencies
The file includes `<stdio.h>`, `<string.h>`, and `<assert.h>`. It depends on GCC-style inline assembly and x87 instructions that are valid in both 32-bit and 64-bit x86 compilation modes. The assembly clobbers `eax`, `cc`, and `memory`; the source comment explicitly warns that the same program is compiled as both a 32-bit and 64-bit test.

## Integration Points
This file integrates with Valgrind's x86/amd64 floating-point regression tests. Its expected output is a table of status-word behavior around the x87 range boundary, allowing Valgrind's x87 instruction emulation and native hardware behavior to be compared.

## Risks
The direct structure-offset stores make layout changes to `Res` unsafe; the assertions catch this at runtime. Floating-point formatting uses `%e`, so output stability depends on C library formatting conventions as well as x87 semantics. The test masks out all status bits except C2, which is intentional for range testing but means other x87 status regressions are not observed here.

## Test/Build Signals
Successful execution exits zero after printing rows for all four instructions and all selected arguments. The key signal is that C2 appears only as expected for out-of-range inputs near and beyond `2^63`. Any layout assertion, assembler failure, or unexpected stdout difference is a build or regression-test failure.
