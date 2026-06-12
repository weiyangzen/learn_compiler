# Research: sources/valgrind/none/tests/ppc64/ldst_multiple.c

## Purpose

`ldst_multiple.c` tests PowerPC load-multiple and store-multiple instructions, especially `lmw` and `stmw`, on the ppc64 test target. It verifies that consecutive general-purpose registers can be loaded from and stored to memory correctly, including nonzero immediate offsets.

## Important APIs and Data Structures

- `HWord_t` is a host-word typedef that is 64-bit under `__powerpc64__` and 32-bit otherwise.
- `test_func_t`, `test_table_t`, and `all_tests[]` provide a small local dispatch table for `test_lmw()` and `test_stmw()`.
- `values[]` contains known 32-bit patterns used as load/store source data.
- Global register variables bind `r27` through `r31` and `r14` to named C variables used by inline assembly.
- `temp[5]` stores saved register contents across tests.
- `SAVE_REGS(addr)` and `RESTORE_REGS(addr)` save/restore registers using `std`/`ld` on ppc64 and `stw`/`lwz` otherwise.
- `test_lmw()` exercises `lmw` into registers `r27` through `r31`.
- `test_stmw()` exercises `stmw` from registers `r27` through `r31` into a result array.

## Control Flow

`main()` iterates through `all_tests[]` and calls each test function. `test_lmw()` points `r14` at `values`, saves callee registers, executes `lmw r27, 0(r14)`, prints five loaded registers, executes `lmw r30, 20(r14)` to load only the tail registers from a nonzero offset, prints again, then restores registers. `test_stmw()` saves registers, initializes `r27` through `r31` from `values`, points `r14` at a result array, executes `stmw r27, 0(r14)`, prints the array, then executes `stmw r30, 20(r14)` and prints the modified array before restoring registers.

## Dependencies

The file depends on ppc inline assembly, GNU register variables, and compiler support for `__attribute__((optimize("-fomit-frame-pointer")))`. The comments and attributes are important because the code modifies `r31`, which GCC may otherwise use as a frame pointer. `Makefile.am` builds this test only under the ppc64 big-endian Linux platform conditional.

## Integration Points

`Makefile.am` conditionally adds `ldst_multiple` to `check_PROGRAMS` for big-endian ppc64 and distributes its expected outputs. The test complements broader load/store instruction coverage by focusing on multiple-register instructions with side effects that are awkward to express in the larger generated `jm-insns` framework.

## Risks

Register clobbering is the main risk. The test deliberately touches callee-save registers and `r31`; failing to save/restore them or compiling without frame-pointer omission can corrupt the call frame. The ppc64 path loads 32-bit values into registers before `stmw`, so expected output depends on the instruction's word-store semantics rather than native 64-bit register printing. The test is gated to big-endian because the instruction behavior/output assumptions are not portable across all ppc64 configurations.

## Test/Build Signals

Build success requires the big-endian ppc64 conditional, inline assembly support for `lmw`/`stmw`, and accepted register bindings. Runtime success prints two `lmw =>` lines and two `stmw =>` result lines matching the known `values[]` patterns and exits zero without corrupting the process frame.
