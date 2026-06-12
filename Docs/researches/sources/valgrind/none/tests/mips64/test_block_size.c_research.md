# Research: sources/valgrind/none/tests/mips64/test_block_size.c

## Purpose

`test_block_size.c` checks Valgrind's handling of MIPS guest basic blocks around branches, jumps, delay slots, and large inline data regions. It encodes two hand-written assembly sequences and reports whether the final register value matches the intended control flow.

## Important APIs/Data Structures

- `test_block_size1()` is a noinline function containing a branch over a block of 56 zero words, a jump to `end1`, and a skipped branch path to `label1`.
- `test_block_size2()` is a noinline function containing a branch over 58 zero words, then a jump with a non-nop delay-slot assignment.
- Both helpers return the final `$a0` value copied into a C `int`.
- `main()` prints `test1 - PASS/FAIL` and `test2 - PASS/FAIL` from those return values.

## Control Flow

Each helper enters an inline assembly block with `.set noreorder` and `.set nomacro` so the branch layout and delay slots are exactly as written. The `.rept` directives emit zero words to enlarge the translated block before the live instructions.

`test_block_size1()` should branch to `begin1`, set `$a0` to zero, jump to `end1`, and avoid the later `label1` assignment. `test_block_size2()` should branch to `begin2`, execute `li $a0, 1`, jump to `end2`, and use the jump delay slot `li $a0, 0` so the returned value is zero.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Requires a MIPS assembler honoring `.set noreorder`, `.set nomacro`, `.rept`, branch delay slots, and register alias `$a0`.
- Uses GCC-style `__attribute__((noinline))` and inline assembly.

## Integration Points

- Integrates with the MIPS64 none-test suite through stdout comparison, likely paired with `test_block_size.stdout.exp`.
- Exercises Valgrind's guest block formation and instruction-skipping behavior when branches cross data-like words.
- Delay-slot handling is an explicit integration point in `test_block_size2()`.

## Risks

- The `.word 0` region is intentionally not executable on the intended path; a decoder or block-boundary bug may try to treat it as code.
- Assembler reordering would invalidate the test, so the `.set` directives are part of the correctness contract.
- The test assumes MIPS delay-slot semantics; it is not portable outside MIPS targets.
- Only two control-flow shapes are checked, so a pass is narrow evidence for the block-size issue.

## Test/Build Signals

- Expected runtime stdout is `test1 - PASS` and `test2 - PASS`.
- Any `FAIL` line indicates incorrect branch/jump/delay-slot behavior or unexpected assembler rewriting.
- Build signal is successful assembly of the inline `.rept` blocks and MIPS branch instructions.
