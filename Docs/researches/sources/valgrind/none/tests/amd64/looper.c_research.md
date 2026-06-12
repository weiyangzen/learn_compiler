# Research: sources/valgrind/none/tests/amd64/looper.c

## Purpose

This test exercises amd64 `loop`, `loopne`, and `loope` instruction semantics under Valgrind. It verifies RCX-based counted branches and the interaction of `loope`/`loopne` with the zero flag.

## Important APIs/Data Structures

The file defines global `long long int arg` and `res`, then implements three assembly functions: `loop_plain`, `loop_ne`, and `loop_e`. Each initializes `%rax` to `999`, loads `%rcx` from `arg`, decrements `%rax` three times per loop body, and stores `%rax` to `res`.

`loop_plain` branches with `loop`. `loop_ne` branches with `loopne`. `loop_e` toggles the zero flag by saving flags with `pushfq`, XORing bit `64` on the stack, restoring with `popfq`, and branching with `loope`.

## Control Flow

`main` calls `loop_plain` once with `arg = 10`, calls `loop_ne` with `10` and `500`, then calls `loop_e` with `10` and `500`. Each call prints the resulting `res`. The loop instructions decrement `%rcx` implicitly and decide whether to branch based on `%rcx` and, for `loope`/`loopne`, ZF.

## Dependencies

The test depends on `<stdio.h>`, GNU C file-scope assembly, amd64 `loop*` instructions, and flag stack operations. It also assumes the assembler accepts local labels and that global C variables can be referenced directly from the assembly block.

## Integration Points

This executable belongs to the Valgrind amd64 `none` test suite. Its output compares against an expected stdout file to validate instruction decoding, branch target handling, RCX decrement semantics, and ZF-dependent loop behavior.

## Risks

`loop*` instructions are uncommon and easy to mishandle in decoders. The conditional variants are risky because they combine implicit counter updates with the current ZF state. The explicit flag inversion in `loop_e` means incorrect flag save/restore translation can masquerade as a loop-instruction failure.

## Test/Build Signals

Successful execution produces deterministic `res = ...` lines for all five calls. A mismatch proportional to three times the iteration count indicates a branch-count issue; a difference between `loopne` and `loope` cases points to ZF interpretation or flag preservation.
