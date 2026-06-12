# Research: sources/valgrind/none/tests/s390x/lpr.c

## Purpose
`lpr.c` tests load-positive instructions for 32-bit, 64-bit, and 32-to-64-bit source forms.

## Important APIs/Data Structures
Helpers `lpr`, `lpgr`, and `lpgfr` execute the corresponding instruction and return the condition code while writing the result through an output pointer. Wrappers `t32`, `t64`, and `t3264` print results.

## Control Flow
`main` prints a section for each instruction family and tests zero, +/-1, signed min/max, unsigned max, and long min/max values as applicable.

## Dependencies
It uses `limits.h`, `stdio.h`, and s390x inline assembly with `ipm`/`srl` to capture condition codes.

## Integration Points
This standalone test checks Valgrind's handling of absolute-value-like load-positive semantics, including minimum negative values that cannot be represented positively.

## Risks
There is an apparent call to `t64(-1)` in the `lpgfr` section among `t3264` calls; report consumers should preserve that behavior as intentional test input unless verified otherwise. Signed/unsigned formatting can also affect expected output.

## Test/Build Signals
Successful execution prints `new:` and `cc:` lines for each case. Build requires assembler support for `lpr`, `lpgr`, and `lpgfr`.
