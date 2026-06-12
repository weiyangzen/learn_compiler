# Research: sources/valgrind/none/tests/s390x/flogr.c

## Purpose
`flogr.c` verifies `FLOGR` semantics for leading-one detection, modified value output, and condition code across register aliasing cases.

## Important APIs/Data Structures
The helper variants are `flogr1`, `flogr2`, and `flogr3`, covering distinct output/input registers, `R2 == R1`, and `R2 == R1 + 1`. `runtest` applies common expected-result checks.

## Control Flow
Each `flogr*` helper executes `FLOGR`, stores result registers 2 and 3, captures condition code via `ipm`, and returns values through pointer parameters. `runtest` checks zero, single-bit, and contiguous-low-bit patterns for bit position, modified value, and condition code. `main` runs all three aliasing variants.

## Dependencies
It includes `opcodes.h` for the `FLOGR` encoded instruction macro and uses standard I/O for diagnostics.

## Integration Points
This standalone test targets VEX/Valgrind support for FLOGR, especially register overlap behavior that can expose incorrect IR temporaries or writeback order.

## Risks
The expected behavior is tightly tied to s390x register-pair semantics. Misdeclared clobbers or register constraints could invalidate the aliasing cases.

## Test/Build Signals
Successful runs are quiet on stderr. Any mismatch prints a specific `modval`, `bitpos`, or `cc` error line.
