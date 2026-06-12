# Research: sources/valgrind/none/tests/mips32/msa_arithmetic.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2b4b37bc4ce4_0001: lines 1-5495
- chunk_29d98700543c_0002: lines 5496-5794

## Synthesized Findings

### chunk_2b4b37bc4ce4_0001 lines 1-5495

# Chunk Research: chunk_2b4b37bc4ce4_0001

Source path: `sources/valgrind/none/tests/mips32/msa_arithmetic.c`
Line range: 1-5495

## Scope

This chunk contains the beginning of a generated-style Valgrind MIPS32 MSA arithmetic test program. It defines shared vector input/output storage, three inline-assembly test macros, opens `main`, gates the test stream behind `#if defined(__mips_msa)`, and emits most of the arithmetic instruction test matrix through line 5495. The chunk ends before the file closes `main` and before later immediate-test blocks finish.

## APIs and Entry Points

- `int main(int argc, char **argv)` starts at line 92. `argc` and `argv` are unused in this chunk.
- `data[32]` is a global table of 32 `unsigned long long` words, treated as sixteen 128-bit MSA vector test operands by pairs of 64-bit words. The values include all-zero, all-one, high-bit, byte/halfword boundary, ordered byte, mixed positive/negative, and patterned constants.
- `out[2]` is a global 128-bit output buffer represented as two `unsigned long long` words.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` is the main vector-vector harness. It loads two 128-bit operands from `data`, executes a three-register MSA instruction, stores the destination vector to `out`, then prints the instruction, destination register, result, and both source vectors.
- `TEST_BIT(instruction, offset, WD, WS, n)` is used for saturation instructions taking a bit-width immediate. It loads one 128-bit operand, executes `instruction WD, WS, n`, stores the result, and prints result plus source.
- `TEST_I5(instruction, offset, WD, WS, imm)` is used for immediate-form arithmetic/min/max instructions with signed or unsigned immediate arguments. It has the same shape as `TEST_BIT` but prints `imm`.

## Control Flow

- Lines 1-22 establish static process-wide state.
- Lines 24-90 define the harness macros. Each macro expands to a standalone block containing one volatile inline assembly sequence followed by one `printf`.
- `main` starts at line 92. The large test stream begins only under `#if defined(__mips_msa)` at line 93.
- There are no loops or helper calls in this chunk. Control flow is a linear sequence of macro invocations. Each invocation performs:
  1. Move the base address of `data` into `$t0`.
  2. Load the destination register with a vector from `data`.
  3. Invert the destination bytes with `xori.b ..., 0xff` as a pre-write sentinel.
  4. Load source register(s) from `data`.
  5. Execute the requested MSA arithmetic instruction.
  6. Move the base address of `out` into `$t0`.
  7. Store the destination vector to `out`.
  8. Print the observed result and input vectors.
- The chunk ends at line 5495 inside the `TEST_I5("mini_s.w", ...)` sequence. The current `main` function and the `#if defined(__mips_msa)` conditional are still open at the chunk boundary.

## Instruction Coverage Visible in This Chunk

The chunk contains 5,402 visible test invocations: 168 complete 32-case instruction/lane groups plus the first 26 cases of `mini_s.w`.

The `TEST_3R` matrix covers four-lane-size groups where applicable:

- Absolute/add/saturating add/vector add: `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`.
- Absolute subtract: `asub_s`, `asub_u`.
- Average and rounded average: `ave_s`, `ave_u`, `aver_s`, `aver_u`.
- Division and modulo: `div_s`, `div_u`, `mod_s`, `mod_u`.
- Dot product and dot-product accumulation/subtraction: `dotp_s`, `dotp_u`, `dpadd_s`, `dpadd_u`, `dpsub_s`, `dpsub_u`.
- Horizontal add/subtract: `hadd_s`, `hadd_u`, `hsub_s`, `hsub_u`.
- Multiply/add/subtract vector forms: `maddv`, `msubv`, `mulv`.
- Min/max vector forms: `max_a`, `max_s`, `max_u`, `min_a`, `min_s`, `min_u`.
- Subtract forms: `subs_s`, `subs_u`, `subsus_u`, `subsuu_s`, `subv`.

The `TEST_BIT` matrix covers saturation groups:

- `sat_s.b/h/w/d`
- `sat_u.b/h/w/d`

The `TEST_I5` matrix begins immediate-form coverage:

- Complete groups in this chunk: `addvi.b/h/w/d`, `maxi_s.b/h/w/d`, `maxi_u.b/h/w/d`, `mini_s.b/h`.
- Partial group in this chunk: `mini_s.w`, cases for destination registers `w0` through `w25`.

## State and Data Handling

- All test operands are read from `data` using byte offsets that are multiples of 8. Because `ld.d` loads two doublewords into an MSA register, each source vector uses `data[offset / 8]` and `data[offset / 8 + 1]`.
- Observed results are stored in `out[0]` and `out[1]`, then printed as a 128-bit hex string with the high word first: `out[1]`, then `out[0]`.
- The macros intentionally initialize the destination register before loading sources. This appears to test that the instruction writes the destination even when the architectural destination is independent from both sources. Some invocations intentionally alias destination and source registers, so later source loads can overwrite the pre-inverted sentinel before execution; this is part of the visible test matrix rather than C-level state.
- The `data` table is never mutated in this chunk. `out` is overwritten once per test case.
- Offsets visible in this chunk stay within the declared `data[32]` table. The largest normal offset is 240, which reads `data[30]` and `data[31]`.

## Dependencies

- C library dependency: `<stdio.h>` for `printf`.
- Compiler/assembler dependency: GNU-style inline assembly and MIPS register naming.
- Architecture dependency: MIPS MSA support. The executable test body is compiled only when `__mips_msa` is defined.
- Assembly dependency: the assembler must accept MSA instructions such as `ld.d`, `st.d`, `xori.b`, and all arithmetic mnemonics emitted by the macro arguments.
- ABI/register dependency: the inline assembly uses `$t0` as a temporary GPR and MSA vector registers `$w0` through `$w31`.

## Risks and Edge Cases

- This file is architecture-specific and will not compile the MSA test stream unless the compiler target defines `__mips_msa`.
- The macros use raw instruction strings, so syntax checking is deferred to the target assembler.
- Inline assembly declares `$t0` and `memory` clobbers but does not express clobbers for MSA vector registers. In this generated standalone test style, the vector registers are explicitly named in the assembly templates, but this can be fragile if the compiler tries to allocate or preserve MSA state around the asm blocks.
- The printed format uses `%016llx` with `unsigned long long` values, which matches the declared `data` and `out` element type in this file.
- Test cases include divisions and modulo operations over pattern data that may include zero lanes. Correct behavior depends on MSA instruction semantics for zero divisors and on the Valgrind/MIPS test expectations outside this chunk.
- Register aliasing is common, including destination equal to one or both sources. Any refactor of the harness must preserve the exact assembly load order because aliasing changes which register value reaches the instruction.
- The chunk boundary interrupts an instruction group. A per-file merged report must not treat `mini_s.w` as complete based on this chunk alone.

## Unresolved Cross-Chunk References

- `main` continues beyond line 5495, including the remaining `mini_s.w` cases and later immediate instruction groups.
- The closing `#else`, diagnostic path for non-MSA builds, `#endif`, `return 0`, and final braces are outside this chunk.
- Expected-output files, build-system rules, and Valgrind test harness integration are not visible in this chunk.
- Whether the instruction order is generated from an external script or mirrored in expected output must be resolved from other repository files or later research chunks.


### chunk_29d98700543c_0002 lines 5496-5794

# Chunk Research: chunk_29d98700543c_0002

Source path: `sources/valgrind/none/tests/mips32/msa_arithmetic.c`
Line range: 5496-5794

## Scope

This chunk is the closing part of the `main()` test body for the MIPS MSA arithmetic test. It continues a generated-looking sequence of `TEST_I5` macro invocations, starting near the end of the `mini_s.w` coverage, then covers full `.d` signed-min-immediate coverage, unsigned-min-immediate coverage across byte/halfword/word/doubleword lanes, subtract-immediate-vector coverage across the same lane widths, and finally closes the `#if defined(__mips_msa)` branch.

The visible code is not algorithmic C logic. It is a table of test cases that expands into inline assembly and `printf()` output through `TEST_I5`, followed by the non-MSA fallback message and `return 0`.

## APIs And Test Surface

- The only local API used in this range is `TEST_I5(instruction, offset, WD, WS, imm)`, defined earlier in the file.
- Each call supplies an MSA instruction mnemonic string, an offset into the global `data` array, a destination MSA vector register, a source MSA vector register, and a 5-bit immediate value.
- Instruction families visible in this chunk:
  - `mini_s.w`: final six signed minimum immediate word-lane cases.
  - `mini_s.d`: 32 signed minimum immediate doubleword-lane cases.
  - `mini_u.b`, `mini_u.h`, `mini_u.w`, `mini_u.d`: 32 cases each for unsigned minimum immediate over byte, halfword, word, and doubleword lanes.
  - `subvi.b`, `subvi.h`, `subvi.w`, `subvi.d`: 32 cases each for subtract-vector-immediate over byte, halfword, word, and doubleword lanes.
- The immediate ranges differ by instruction family: `mini_s.*` uses signed-looking literals, including negative values such as `-16`, while `mini_u.*` and `subvi.*` use nonnegative immediates in the `0..31` range.
- The destination registers cover `w0` through `w31` for each complete instruction/lane group. Several cases intentionally use the same source and destination register, for example `w30, w30`, to exercise in-place behavior.

## Control Flow

At runtime, control reaches this chunk only inside `main()` and only when `__mips_msa` is defined at compile time.

For each `TEST_I5` expansion:

1. Inline assembly moves the address of global `data` into `$t0`.
2. It loads 128 bits from `data + offset` into the destination MSA register using `ld.d`.
3. It applies `xori.b` with `0xff` to the destination register before loading the true source register. This poisons the destination with a non-source value before the tested instruction runs.
4. It loads the source MSA register from the same `data + offset`.
5. It emits the requested immediate-form MSA instruction, such as `mini_u.w $w28, $w30, 10`.
6. It stores the destination register to global `out` with `st.d`.
7. It prints the instruction, destination register value from `out`, and the source vector value from `data`.

After the final MSA test, the chunk closes the MSA-only branch. If the file is built without `__mips_msa`, the alternative branch prints `This test requires MSA extension.` and performs no vector tests. Both branches return `0`.

## State And Data Effects

- The chunk reads from the global `data[32]` vector corpus through offsets from `0` to `240`, plus selected repeated offsets for `w31` cases.
- Each test writes two 64-bit words to global `out[2]`; the previous result is overwritten on every `TEST_I5` call.
- Each test writes one line to standard output through `printf()`. The output is the observable oracle for Valgrind's MSA instruction behavior.
- Inline assembly mutates MSA vector registers named by the macro arguments and clobbers `$t0` and `memory`.
- The C variables `argc` and `argv` are not used in this chunk or in the visible `main()` body.

## Dependencies

- The `TEST_I5` macro is defined earlier in the same file and supplies the inline assembly template plus the print format.
- Global `data` and `out` are defined earlier in the same file and are shared by all test macros.
- The code depends on a MIPS toolchain that accepts MSA register names, MSA instructions, `.set push`, `.set noreorder`, `ld.d`, `st.d`, and the immediate syntax emitted by macro stringification.
- The `__mips_msa` preprocessor symbol controls whether the test cases compile or the fallback message is used.
- `stdio.h` is required for `printf()`.
- Runtime validation depends on Valgrind's MIPS/MSA instruction implementation and on the surrounding test harness comparing stdout against expected output.

## Risks And Invariants

- The chunk starts mid-family at `mini_s.w`, so interpreting the complete word-lane signed-min coverage requires the preceding chunk.
- `TEST_I5` stringifies the immediate directly into assembly. Negative immediates for `mini_s.*` must stay within the instruction's signed immediate encoding accepted by the assembler.
- Offsets are byte offsets into an `unsigned long long data[32]` array and are divided by 8 in the print path. They must remain 8-byte aligned and within the 256-byte `data` object.
- The repeated `w31` cases use non-sequential offsets rather than the regular `0..240` stride. This appears deliberate to vary input vectors for the final register case and should not be normalized mechanically.
- Some source/destination pairs alias, especially `w30, w30` and same-register cases such as `w18, w18`; this is important for testing destructive destination semantics.
- The non-MSA fallback is the only behavior on non-MSA builds. Accidentally moving `#else` or `#endif` would either expose MSA assembly to unsupported builds or skip tests on supported builds.
- The printed order is part of the test contract. Reordering calls changes stdout even if individual instruction behavior is unchanged.

## Unresolved Cross-Chunk References

- The beginning of `main()` and the earlier MSA arithmetic families are outside this chunk.
- The first `mini_s.w` cases are before line 5496; this range only includes its final six calls.
- `TEST_I5`, `TEST_3R`, `TEST_BIT`, `data`, and `out` are defined before the requested range.
- Expected-output files or harness rules that consume this stdout are outside this source chunk.
- The precise ISA semantics of `mini_s`, `mini_u`, and `subvi` are external to the C file and live in the MIPS MSA specification and Valgrind's decoder/execution implementation.

