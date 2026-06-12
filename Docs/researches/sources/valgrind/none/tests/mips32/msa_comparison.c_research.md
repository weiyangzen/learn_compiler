# Research: sources/valgrind/none/tests/mips32/msa_comparison.c

## Purpose

`msa_comparison.c` is a Valgrind none-test for MIPS32 MSA comparison and vector-branch instructions. It drives many fixed MSA instruction forms through inline assembly, stores the resulting vector or branch accumulator, and prints deterministic output for comparison against expected test logs.

The test is compiled as a normal C program but its useful path is gated by `#if defined(__mips_msa)`. Non-MSA builds print `This test requires MSA extension.` and exit successfully.

## Important APIs/Data Structures

- `data[32]` is the fixed 256-byte vector input corpus. Consecutive pairs of `unsigned long long` values form one 128-bit MSA vector loaded by `ld.d`.
- `out[2]` receives the 128-bit vector result from comparison/immediate comparison tests through `st.d`.
- `outi` receives the scalar branch-path accumulator used by the MSA branch tests.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` loads two source vectors, executes a three-register comparison such as `ceq.*`, `cle_*.*`, or `clt_*.*`, stores `WD`, and prints result plus source operands.
- `TEST_I5(instruction, offset, WD, WS, imm)` loads one source vector, executes an immediate comparison such as `ceqi.*`, `clei_*.*`, or `clti_*.*`, stores `WD`, and prints result plus source operand.
- `TEST_COP1(instruction, offset, WT)` loads one vector and executes MSA branch-on-zero or branch-on-nonzero forms, recording a small arithmetic path sum in `outi`.

## Control Flow

`main()` contains all active test sequencing. On MSA-capable builds it expands hundreds of macro invocations in a fixed order.

For register-register comparisons, `TEST_3R` moves the address of `data` into `$t0`, loads `WD` from `offset1`, flips `WD` with `xori.b` to avoid accidentally preserving an old destination value, reloads `WS` from `offset1`, loads `WT` from `offset2`, executes the target comparison instruction, stores `WD` to `out`, and prints the computed vector and both input vectors.

For branch tests, `TEST_COP1` emits local labels built from the instruction name and vector register. It initializes `$t1`, loads `WT`, executes the tested `bz.*` or `bnz.*` branch twice around small `addiu` increments, stores the final sum to `outi`, and prints the input vector plus branch sum. The sum distinguishes which control-flow edges were taken.

For immediate comparisons, `TEST_I5` follows the same load/invert/reload/store pattern as `TEST_3R`, but executes the instruction with a literal immediate instead of a second vector source.

## Dependencies

- Standard C dependency is limited to `<stdio.h>` for `printf`.
- The useful build requires a MIPS compiler/assembler that defines `__mips_msa` and accepts MSA registers `w0` through `w31`.
- Inline assembly uses MIPS GPR temporaries such as `$t0` and `$t1`, MSA load/store operations (`ld.d`, `st.d`), `xori.b`, branch labels, and `.set push`, `.set noreorder`, `.set pop`.
- Test correctness depends on assembler support for the exact stringified instruction mnemonics emitted by the macros.

## Integration Points

- This file is part of Valgrind's `none/tests/mips32` instruction-validation suite. Its printed output is the observable contract consumed by the test harness and expected-output files.
- It integrates with Valgrind MIPS MSA instruction decoding and execution by running real MSA instructions under Valgrind and comparing stdout against known-good native semantics.
- The three macro families intentionally cover all vector registers and varied source/destination aliasing cases, so the file also probes register allocation, register alias handling, and destination overwrite behavior in the emulator.

## Risks

- The inline assembly is MIPS/MSA-specific and will not assemble on non-MIPS or MIPS toolchains without MSA enabled.
- Many macro invocations depend on byte offsets into `data`; changing `data` layout or element type would silently alter expected output for every test.
- Output formatting is part of the regression surface. Even harmless-looking format changes can break Valgrind expected-output comparisons.
- `TEST_COP1` uses string-concatenated labels based on instruction and register arguments. New instruction strings must remain valid in assembler labels or the macro will fail to assemble.
- The clobber lists mention GPR temporaries and memory, but MSA vector registers are embedded in the assembly template. Any compiler/toolchain behavior that assumes vector register state across the asm blocks could be fragile.

## Test/Build Signals

- Non-MSA build signal: the program compiles the fallback path and prints `This test requires MSA extension.`
- MSA build signal: the program emits a long deterministic stream of lines beginning with instruction names such as `ceq.b`, `bnz.v`, and `clti_u.d`.
- Coverage signal: each listed instruction family is invoked 32 times across different vector registers and offsets. Register-register coverage includes `ceq`, signed/unsigned `cle`, and signed/unsigned `clt` for byte, halfword, word, and doubleword lanes. Immediate coverage includes `ceqi`, signed/unsigned `clei`, and signed/unsigned `clti` for the same lane widths. Branch coverage includes `bz` and `bnz` for byte, halfword, word, doubleword, and vector-wide forms.
- Practical validation is stdout diffing under the Valgrind test runner against the corresponding expected output, plus build validation with a MIPS32 MSA-capable compiler.
