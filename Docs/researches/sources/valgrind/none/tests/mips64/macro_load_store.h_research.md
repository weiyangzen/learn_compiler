# Research: sources/valgrind/none/tests/mips64/macro_load_store.h

## Purpose
This header is the shared load/store harness for MIPS64 Valgrind tests. It provides inline-assembly macros for integer loads, integer stores, FPU loads/stores, and indexed FPU memory operations, all with consistent trace printing.

## Important APIs/data structures
The header includes `const.h`, which supplies `RegWord`, `FMT_REGWORD`, `N`, `reg_val1`, `reg_val2`, `reg_val_zero`, and initialization helpers. `TEST1` loads an integer value from `mem + offset`. `TEST2` stores a doubleword loaded from `reg_val2` into `reg_val_zero + offset` and reads back two aligned doublewords around the store. `TEST3` and `TEST3w` load doubleword or word FPU values. `TEST4` stores from an FPU register to memory. `TEST5` and `TEST5w` perform indexed FPU loads. `TEST6` performs indexed FPU stores.

## Control flow
The macros expand into scoped volatile assembly blocks. They compute effective addresses with base plus offset, execute the caller-provided instruction mnemonic, move results into C variables or inspect destination memory, and print instruction, offset, and output values.

## Dependencies
The header depends on `const.h` for test fixtures and formatting. Its macro bodies depend on MIPS64 general registers, FPU registers, `daddu`, `ld`, `dmtc1`, `dmfc1`, and related assembler support. It assumes callers include `stdio.h` before expansion.

## Integration points
Within this work item, `load_store.c` uses the integer load/store macros and `fpu_load_store.c` uses the FPU memory macros. The header is the integration layer between common data fixtures and individual instruction-driver files.

## Risks
The macros assume fixed scratch registers `$t0` through `$t3` and FPU registers such as `$f0` and `$f3`, so clobber accuracy is important. `TEST2` aligns the destination address down before reading back two doublewords; this is useful for unaligned stores but can surprise readers expecting only the exact target address. The macros do not include `memory` clobbers even though several read and write memory, which could matter if reused in more optimized contexts.

## Test/build signals
Successful consumer builds validate macro expansion and register constraints. Runtime stdout should show stable offsets and hexadecimal outputs for both little- and big-endian expected files, with ISA-specific sections controlled by the including source files.
