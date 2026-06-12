# Research: sources/valgrind/none/tests/mips64/cvm_atomic.c

## Purpose
This file is a deterministic instruction sweep for Cavium OCTEON2 atomic and bit-count/add instructions. It checks Valgrind's handling of OCTEON-specific atomic memory instructions and scalar operations by printing register and memory results after each inline-assembly case.

## Important APIs/Data Structures
`N` is 256. `reg_val_double` is initialized by `init_reg_val_double()` using a fixed recurrence; `reg_val_double_copy` is reset by `copy_reg_val_double()` before mutating atomic tests. `TEST1_32` and `TEST1_64` exercise load-atomic increment/decrement/set/clear instructions and report both returned register value and memory. `TEST2` covers `baddu`, `pop`, and `dpop`. `TEST3` covers store atomic add instructions `saa` and `saad`. `TEST4_32` and `TEST4_64` cover load atomic add and swap forms. The `cvm_op` enum enumerates `BADDU`, `POP`, `DPOP`, `SAA`, `SAAD`, `LAA`, `LAAD`, `LAW`, `LAWD`, `LAI`, `LAID`, `LAD`, `LADD`, `LAS`, `LASD`, `LAC`, and `LACD`.

## Control Flow
`main()` runs only when `_MIPS_ARCH_OCTEON2` is defined. It initializes the operand array, iterates across every `cvm_op`, and dispatches through a `switch`. Each case loops over aligned offsets, resets the mutable memory copy where needed, executes the relevant inline instruction, then prints the observed register/memory state.

## Dependencies
The file includes `<stdio.h>`. It depends on the compiler assembler accepting OCTEON2 mnemonics and MIPS64 addressing/register syntax. The atomic tests assume aligned accesses into the `unsigned long long` arrays and use `lw` for word observations and `ld` for doubleword observations.

## Integration Points
This test feeds Valgrind's MIPS/OCTEON instruction decoder and memory side-effect modeling. It is especially relevant to atomic read-modify-write semantics because the expected stdout reflects both the returned old value and the post-instruction memory value.

## Risks
The macros hard-code `$t0` through `$t3` but clobber numeric registers `$12` and `$13` in several cases; clobber mismatches could be compiler-sensitive. The word atomic tests operate on a 64-bit backing array, so offset/alignment assumptions are part of the oracle. On non-OCTEON2 builds the body compiles out and gives no coverage.

## Test/Build Signals
Build success requires an OCTEON2-capable MIPS assembler. Runtime success is a complete deterministic stdout stream for every enum case without alignment traps or illegal instructions. I did not execute it locally because the required MIPS OCTEON2 runtime is not available.
