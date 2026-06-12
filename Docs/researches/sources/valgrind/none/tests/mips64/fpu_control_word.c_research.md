# Research: sources/valgrind/none/tests/mips64/fpu_control_word.c

## Purpose
This file tests direct movement between a general-purpose register and the MIPS floating-point control/status register `$31` through `ctc1` and `cfc1`. It verifies that values written into the FPU control word can be read back through Valgrind's instruction emulation.

## Important APIs/data structures
The only local API is the `TESTINST_CFC1_CTC1(N)` macro. On hard-float builds, it moves the input value into `$t0`, executes `ctc1 $t0, $31`, reads `$31` back with `cfc1 $t1, $31`, moves `$t1` to a C variable, and prints `out` and `in`. On non-hard-float builds the macro expands to nothing.

## Control flow
`main()` prints a `CTC1, CFC1` header and iterates `i` from `0` through `1023`, invoking the macro for each value. The loop is always present, but it emits useful instruction work only when `__mips_hard_float` is defined.

## Dependencies
The file includes only `stdio.h`. It has no dependency on the shared MIPS test macro headers. Its architecture dependencies are entirely in inline assembly and the `__mips_hard_float` preprocessor guard.

## Integration points
This is a focused stdout regression test for Valgrind's handling of FPU control-register transfer instructions. It complements the arithmetic tests, which read FCSR after operations, by explicitly writing and reading the control word over a range of low values.

## Risks
Writing arbitrary low bits into FCSR can interact with reserved, exception, enable, or rounding-mode fields differently across hardware or emulated ISA revisions. The macro does not mask unsupported bits before comparing readback behavior. Since the macro is empty on soft-float, a soft-float test run can pass without exercising the target behavior.

## Test/build signals
On hard-float MIPS64, the expected signal is 1024 lines where `out` reflects the architecture-visible result of writing each `in` value to FCSR. Build failures would usually indicate unavailable FPU control instructions or incompatible assembler register naming.
