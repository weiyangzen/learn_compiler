# Research: sources/valgrind/none/tests/mips64/unaligned_load_store.c

## Purpose

`unaligned_load_store.c` validates pre-MIPSr6 word unaligned load merge instructions `lwl` and `lwr`. It records memory before and after each instruction family to show exactly how merged words are stored back.

## Important APIs/Data Structures

- `mem[]` is an eight-element `unsigned int` buffer initialized with recognizable word patterns.
- `printMem(char *s)` prints a label and `mem[0]` through `mem[6]`.
- The inline assembly loads `mem[0]` into temporary registers, merges bytes from offsets 4 through 7 with `lwl` or `lwr`, and stores the results into `mem[2]` through `mem[5]`.

## Control Flow

`main()` first prints `PRE lwl`. On ISA revisions older than 6, it executes the `lwl` sequence and prints `POST lwl`. It then restores all eight `mem` words to their initial values, prints `PRE lwr`, executes the `lwr` sequence, and prints `POST lwr`.

On MIPSr6 or newer, only the initial `PRE lwl` memory dump is printed because the instruction bodies are guarded out.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Requires MIPS instructions `lw`, `lwl`, `lwr`, and `sw` on pre-r6 targets.
- Depends on `__mips_isa_rev` to avoid assembling/running removed instructions on r6.
- Inline assembly clobbers `$a0`, `$t0`-`$t3`, condition codes, and memory.

## Integration Points

- Integrates with endian-specific MIPS64 expected stdout files.
- Exercises Valgrind's `lwl`/`lwr` merge semantics and memory writeback after merged loads.
- The explicit memory dumps make it a black-box regression test for guest-visible word values.

## Risks

- Endianness changes the expected merged word values.
- The r6 guard leaves partial stdout (`PRE lwl`) without the main coverage.
- `printMem()` intentionally prints only indices 0 through 6 although `mem[7]` exists for restoration; changing that would alter expected output.
- The test assumes `unsigned int` is a 32-bit word.

## Test/Build Signals

- Active pre-r6 runs print `PRE lwl`, `POST lwl`, `PRE lwr`, and `POST lwr` dumps.
- Correctness is stdout diffing against the selected `unaligned_load_store.stdout.exp-*`.
- Build signal is successful assembly of `lwl`/`lwr` on a pre-r6 MIPS target.
