# Research: sources/valgrind/none/tests/mips64/rotate_swap.c

## Purpose

`rotate_swap.c` is a MIPS64 Valgrind none-test for release-2 rotate and byte/halfword swap instructions. It runs fixed 64-bit input patterns through `drotr`, `drotr32`, `drotrv`, `dsbh`, `dshd`, and `wsbh`, then prints the observed result for stdout comparison.

The executable only performs the instruction coverage when compiled as MIPS64 with ISA revision 2 or newer. Otherwise it prints a short message that the test is for `mips64r2` instructions.

## Important APIs/Data Structures

- `TESTINST_DROTR(instruction, in, SA)` emits an immediate rotate instruction, captures `$t0`, and prints instruction name, input, output, and shift amount.
- `TESTINST_DROTRV(instruction, in, SA)` is the variable-shift counterpart. It loads the shift amount into `$t2` and executes the named register-form rotate.
- `TESTINST_DSWAP(instruction, in)` emits a two-register byte/halfword swap form and prints input and output.
- The data set is embedded as macro call constants rather than arrays. Values include all-ones regions, zero/low-bit boundaries, mixed hex patterns, and sign-bit-sensitive high words.

## Control Flow

`main()` is a straight-line sequence under `#if (__mips == 64) && (__mips_isa_rev >= 2)`. It prints section headers and expands 20 cases each for `drotr`, `drotr32`, `drotrv`, `dsbh`, `dshd`, and `wsbh`.

Each macro initializes temporary registers, moves C operands into MIPS GPRs, runs exactly one target instruction, moves the result back to C, and prints one deterministic line. There is no computed pass/fail decision; the harness determines correctness by matching stdout against expected output.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Requires a MIPS64 compiler/assembler accepting `$t0`-style register names and the tested release-2 instructions.
- Depends on inline assembly constraints preserving named clobbers for `$t0`, `$t1`, and sometimes `$t2`.
- The meaningful path depends on predefined compiler macros `__mips` and `__mips_isa_rev`.

## Integration Points

- Integrates with the Valgrind none-test suite as a stdout regression test for MIPS64 instruction decoding and execution.
- The companion `.vgtest` and expected stdout variants select the right output for MIPS64 ISA revisions.
- It specifically probes Valgrind's 64-bit rotate semantics, 32-plus rotate encodings, variable shift amount masking, and byte/halfword reordering behavior.

## Risks

- The macro casts the printed input through `(long long) in` while using `%llx`; this is stable for the constants here but would be fragile if operand types changed.
- Output order and exact format strings are the test contract.
- The release-2 guard means builds on unsupported targets only exercise the fallback message, not instruction semantics.
- Inline assembly names fixed temporary registers, so moving this code into a larger optimized context would require careful clobber review.

## Test/Build Signals

- Successful MIPS64r2-or-newer runs produce six section headers and 120 result lines.
- Unsupported builds print `This test is testing mips64r2 instructions.` and return zero.
- Useful validation is a MIPS64 Valgrind test-harness run comparing stdout to the rotate/swap expected-output file for the active ISA revision.
