# Research: sources/valgrind/none/tests/ppc64/isa_3_1_register_defines.h

## Purpose

`isa_3_1_register_defines.h` binds C variables to specific ppc64 general-purpose, floating-point, vector-scalar, and accumulator-related registers for ISA 3.1 tests. These fixed bindings let instruction-test code set up operands and read results using predictable architectural registers rather than compiler-selected temporaries.

## Important APIs and Data Structures

- `ACCNUM` defines the accumulator number used by the tests.
- `TEST_ACC0` through `TEST_ACC3` are vector variables bound to `vs16` through `vs19`, modeling the four VSR rows associated with the selected accumulator.
- `XTp0` and `XTp1` bind a paired target/source register to `vs20` and `vs21`.
- `vec_xa`, `vec_xc`, and `vec_xb` bind vector operands to `vs22`, `vs23`, and `vs24`, with comments documenting overlap with paired operand forms.
- `frsb`, `frsbp`, `frt`, and `frtp` bind floating register-pair operands/results around `fr26` through `vs29`.
- `ra`, `rb`, `rc`, `rs`, `rsp`, `rt`, and `rtp` bind 64-bit general-purpose operands/results to `r20` through `r27`.
- External helpers `get_vsrhd_vs26()`, `get_vsrhd_vs27()`, `get_vsrhd_vs28()`, and `get_vsrhd_vs29()` expose high-doubleword values for selected VSRs; `vsrd` is an external result-related value.

## Control Flow

The file has no executable control flow. Its effect occurs at compile time through global `register ... __asm__("...")` declarations. Any including source can assign to these names before inline assembly, execute an instruction that references the corresponding architectural registers, then read the bound variables or helper-returned VSR halves afterward.

## Dependencies

The header requires a compiler supporting GNU global register variables, ppc64 register names, vector types, `uint64_t`, and the targeted VSR/FPR/GPR register namespace. It is included by `isa_3_1_helpers.h`, which is in turn used by ISA 3.1 tests built with `Makefile.am`'s Power10-oriented flags.

## Integration Points

This file is the lowest-level register allocation contract for the ISA 3.1 test family. It integrates with helper routines that initialize target/source registers, dump VSX arguments, and collect results. Its comments document aliasing between accumulator rows and VSRs, which is important for tests covering matrix/accumulator-style Power10 instructions.

## Risks

Global fixed-register variables are inherently fragile: the compiler must not need those registers for incompatible purposes, and all including translation units must agree on the binding contract. Register aliasing comments show intentional overlap between operand forms; accidental reuse can hide bugs or corrupt expected inputs. The file assumes 64-bit ppc register width for GPR bindings. The accumulator comment contains repeated example text for `ACC[7][0]`, so readers should rely on the actual register declarations for the tested mapping.

## Test/Build Signals

Build success with ISA 3.1 test sources is the primary signal that the compiler accepts the register bindings. Runtime signals are stable operand/result values across tests that use the bound registers, especially paired-register and accumulator-row cases where incorrect allocation would produce visibly wrong result buffers or mismatched expected output.
