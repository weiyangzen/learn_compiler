# Research: sources/valgrind/none/tests/ppc32/ldst_multiple.c

## Purpose

`ldst_multiple.c` tests PowerPC load-multiple and store-multiple behavior for `lmw` and `stmw`. It verifies contiguous register loads/stores from `r27` through `r31`, plus nonzero displacement forms that start at `r30`.

## Important APIs and Data Structures

- `test_func_t` is a no-argument test function pointer.
- `test_table_t` pairs a test function with a description used by `main`.
- `values[]` is the source word pattern used for loads and register initialization.
- `temp[5]` saves callee-save registers before tests mutate `r27` through `r31`.
- Global register variables bind `r27`-`r31` and `r14` to C variables.
- `SAVE_REGS(addr)` and `RESTORE_REGS(addr)` are width-specific assembly macros. PPC32 uses `stw`/`lwz` with 4-byte spacing; PPC64 uses `std`/`ld` with 8-byte spacing.

## Control Flow

`main` iterates `all_tests` and calls `test_lmw` then `test_stmw`. Both functions use `optimize("-fomit-frame-pointer")` because the test manipulates `r31`, which GCC may otherwise use as a frame pointer.

`test_lmw` points `r14` at `values`, saves `r27`-`r31`, runs `lmw r27,0(r14)`, prints all five target registers, then runs `lmw r30,20(r14)` to reload only `r30` and `r31` from a nonzero offset. It restores the saved registers before returning.

`test_stmw` initializes registers from `values`, points `r14` at a zeroed `result[7]`, runs `stmw r27,0(r14)`, prints the whole result buffer, then runs `stmw r30,20(r14)` so only the tail words are overwritten. It restores saved registers before returning.

## Dependencies

- `<stdio.h>` and `<stdint.h>`.
- GCC global register variables and inline assembly.
- PPC assembler support for `lmw`, `stmw`, `lwz`, `stw`, `ld`, and `std`.
- PPC32/PPC64 conditional compilation through `__powerpc64__`.

## Integration Points

This is a standalone Valgrind PPC test executable. Its stdout encodes expected register and memory effects of multiple-register load/store instructions and can be compared by the test harness. It shares the PPC test-suite style of direct inline assembly and deterministic printed output.

## Risks

- Mutating `r31` is compiler-sensitive; the explicit frame-pointer omission attribute is essential.
- PPC64 support is partial around `lmw`/`stmw` semantics because these instructions load/store 32-bit words while saved registers are host-word sized.
- The format strings differ by PPC32/PPC64, so mismatched build target or integer width assumptions can corrupt output.
- The tests depend on register allocation not conflicting with the fixed global register variables.

## Test and Build Signals

Successful execution prints two `lmw => ...` lines and two `stmw => ...` lines. The second line in each pair is the nonzero-offset case, where earlier registers or earlier result words should remain unchanged except for the intended tail positions.
