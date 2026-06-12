# Research: sources/valgrind/none/tests/mips64/load_store.c

## Purpose
This file is the broad MIPS64 integer load/store smoke test. It covers byte, halfword, word, doubleword, unsigned variants, and pre-r6 left/right unaligned helper instructions through the shared load/store macro harness.

## Important APIs/data structures
The driver uses `init_reg_val2()`, `init_reg_val_zero()`, `TEST1`, and `TEST2` from `macro_load_store.h`. The source arrays are `reg_val1` and `reg_val2`; the destination array for stores is `reg_val_zero`. The loop bounds are based on `N`, `sizeof(int)`, and `sizeof(unsigned long long)`.

## Control flow
`main()` initializes `reg_val2`, then performs load sections. Byte loads (`lb`, `lbu`) test every byte across both source arrays. Halfword loads (`lh`, `lhu`) step by 2, word loads (`lw`, `lwu`) step by 4, and doubleword loads (`ld`) step by 8. On pre-r6 targets it also tests `ldl`, `ldr`, `lwl`, and `lwr` at byte granularity. Store sections reset `reg_val_zero` before each family, then test `sb`, `sd`, optional `sdl`/`sdr`, `sh`, `sw`, and optional `swl`/`swr`.

## Dependencies
The file includes `stdio.h`, `pub_core_basics.h`, and `macro_load_store.h`. Within the listed files, the macro header supplies the data arrays, initialization helpers, inline assembly, and formatted result printing.

## Integration points
This is a central consumer of `macro_load_store.h` for integer memory instruction validation. Its output is sensitive to MIPS64 endianness and ISA revision and should align with the corresponding Valgrind `.stdout.exp` variants.

## Risks
Pre-r6 left/right instructions are not tested on r6 by design. Store tests inspect aligned doubleword windows around the destination, so a failure can arise from address calculation, store semantics, or post-store inspection. Some loops deliberately avoid the last element with `(N-1)*s2` to keep inspection in bounds; changing `N` or array sizes in the macro header must preserve that invariant.

## Test/build signals
The expected build signal is clean MIPS64 compilation with the shared macro header. Runtime signal is a stable stdout stream covering every enabled mnemonic and offset. Expected-output differences by endianness and r6/pre-r6 are normal.
