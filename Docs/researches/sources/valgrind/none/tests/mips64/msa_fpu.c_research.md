# Research: sources/valgrind/none/tests/mips64/msa_fpu.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_74ecf73c8f36_0001: lines 1-4757
- chunk_913edfc915ba_0002: lines 4758-9014
- chunk_82cb166629a5_0003: lines 9015-12217

## Synthesized Findings

### chunk_74ecf73c8f36_0001 lines 1-4757

# Chunk Research: chunk_74ecf73c8f36_0001

Source path: `sources/valgrind/none/tests/mips64/msa_fpu.c`  
Line range: 1-4757

## Scope And Purpose

This chunk contains the start of Valgrind's MIPS64 MSA floating-point test source. It defines global test buffers, floating-point fixture data, helper comparators for approximate reciprocal-square-root output, macro-based inline-assembly test drivers, and the first large portion of `main`.

The active test code is guarded by `#if defined(__mips_msa)`, so these lines are meaningful only for MIPS targets whose compiler exposes MSA support. In this chunk, `main` initializes `msacsr` and then emits thousands of deterministic `TEST_3RF` cases for MSA floating-point max/min and comparison instructions. The chunk ends before `main` closes and cuts off the last `fsueq.d` case group.

## APIs And Entry Points

- `int main(int argc, char **argv)` starts at line 353. In this range it only executes under `__mips_msa`, initializes `msacsr = 0`, and then invokes many macro-expanded inline-assembly tests.
- `withinEpsOfF(float *p_out, float *p_exp, unsigned long long *data, unsigned offset)` is compiled only under `__mips_msa`. It compares four `float` lanes with NaN matching, subnormal tolerance by one integer bit pattern, and an absolute `EPS` tolerance.
- `withinEpsOfD(double *p_out, double *p_exp, unsigned long long *data, unsigned offset)` is the two-lane double variant of the same comparison idea.
- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` is the only macro used by `main` in this chunk. It loads two MSA vector operands from fixture data, runs a three-register MSA floating-point instruction, stores the destination vector into global `out`, reads `msacsr`, and prints the input/output vector words.
- Additional macros are defined here but not exercised in this line range: `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, `TEST_MSA_FPU_REG32`, `TEST_MSA_FPU_REG64`, `TEST_FPU_MSA_REG32`, and `TEST_FPU_MSA_REG64`. Later chunks likely use them for fused/three-source operations, unary operations, reciprocal-square-root validation, and MSA/FPU register-transfer tests.

## State And Fixtures

- `out[2]` is the shared 128-bit destination buffer used by most macro-expanded tests.
- `msacsr` is the MSA control/status register value. `main` sets it to zero, `TEST_3RF` writes it to MSA control register `$1` with `ctcmsa`, and then reads it back with `cfcmsa` after the tested instruction.
- `flt`, `flto`, `dbl`, and `reg` are global scalar scratch values. In this chunk `flt`, `flto`, and `dbl` are only used by register-transfer macros that are defined but not invoked; `reg` is declared but not used in the visible range.
- `datad[]` is a packed double fixture set containing negative/positive infinity, large finite values, subnormals, signed zero, ordinary finite values, qNaN, and sNaN encodings. Double tests use offsets in 16-byte vector units across this data.
- `dataf[]` is a packed single-precision fixture set stored as 64-bit words containing two 32-bit float encodings each. It includes infinities, subnormals, signed zero, finite values, qNaN, and sNaN.
- `data16[]` is a packed 16-bit fixture table. It is defined in this chunk but not used by visible invocations; later chunks may use it for half-precision or 16-bit lane tests.
- `frsqrt_out` and `frsqrt_exp` are anonymous-union globals used by reciprocal-square-root macros. They overlay two 64-bit words with `double[2]` and `float[4]`.

## Control Flow

The helper functions are straight-line comparators with special handling for NaN and subnormal lanes. `withinEpsOfF` compares lanes in a reordered mapping: output lanes `[2,3,0,1]` are compared against expected lanes `[0,1,2,3]`. `withinEpsOfD` compares output `[0,1]` against expected `[1,0]`. This lane rotation is important context for later `frsqrt` tests.

`TEST_3RF` expands to a scoped inline-assembly block:

1. Push assembler settings and use `.set noreorder`.
2. Load `msacsr` into MSA control register `$1`.
3. Move the fixture pointer into `$t0`.
4. Load the destination vector from `offset1`, invert it with `xori.b` as a dirty initial value, then load `WS` from `offset1` and `WT` from `offset2`.
5. Execute the supplied instruction string against `$WD`, `$WS`, and `$WT`.
6. Store `$WD` into global `out`.
7. Read MSA control register `$1` back into `msacsr`.
8. Print destination output, source operand words, and resulting `msacsr`.

`main` is a generated/expanded-style list of independent test cases. There are no loops in the visible test body despite `int i` being declared. Each invocation uses a fixed instruction, fixture table, byte offsets, and MSA vector register tuple. Register tuples intentionally include aliasing cases such as all operands sharing one register or destination matching a source, which tests translator behavior under register overlap.

## Instruction Coverage In This Chunk

All visible `main` invocations use `TEST_3RF`. Counts and line spans within this chunk are:

| Instruction | Cases | Lines |
| --- | ---: | --- |
| `fmax.w` | 100 | 359-458 |
| `fmax.d` | 100 | 459-558 |
| `fmax_a.w` | 100 | 559-658 |
| `fmax_a.d` | 100 | 659-758 |
| `fmin.w` | 100 | 759-858 |
| `fmin.d` | 100 | 859-958 |
| `fmin_a.w` | 100 | 959-1058 |
| `fmin_a.d` | 100 | 1059-1158 |
| `fcaf.w` | 100 | 1159-1258 |
| `fcaf.d` | 100 | 1259-1358 |
| `fceq.w` | 100 | 1359-1458 |
| `fceq.d` | 100 | 1459-1558 |
| `fcle.w` | 100 | 1559-1658 |
| `fcle.d` | 100 | 1659-1758 |
| `fclt.w` | 100 | 1759-1858 |
| `fclt.d` | 100 | 1859-1958 |
| `fcne.w` | 100 | 1959-2058 |
| `fcne.d` | 100 | 2059-2158 |
| `fcor.w` | 100 | 2159-2258 |
| `fcor.d` | 100 | 2259-2358 |
| `fcueq.w` | 100 | 2359-2458 |
| `fcueq.d` | 100 | 2459-2558 |
| `fcule.w` | 100 | 2559-2658 |
| `fcule.d` | 100 | 2659-2758 |
| `fcult.w` | 100 | 2759-2858 |
| `fcult.d` | 100 | 2859-2958 |
| `fcun.w` | 100 | 2959-3058 |
| `fcun.d` | 100 | 3059-3158 |
| `fcune.w` | 100 | 3159-3258 |
| `fcune.d` | 100 | 3259-3358 |
| `fsaf.w` | 100 | 3359-3458 |
| `fsaf.d` | 100 | 3459-3558 |
| `fseq.w` | 100 | 3559-3658 |
| `fseq.d` | 100 | 3659-3758 |
| `fsle.w` | 100 | 3759-3858 |
| `fsle.d` | 100 | 3859-3958 |
| `fslt.w` | 100 | 3959-4058 |
| `fslt.d` | 100 | 4059-4158 |
| `fsne.w` | 100 | 4159-4258 |
| `fsne.d` | 100 | 4259-4358 |
| `fsor.w` | 100 | 4359-4458 |
| `fsor.d` | 100 | 4459-4558 |
| `fsueq.w` | 100 | 4559-4658 |
| `fsueq.d` | 99 | 4659-4757 |

The covered instructions fall into three visible groups:

- Floating-point max/min operations: `fmax`, `fmax_a`, `fmin`, `fmin_a`, each for `.w` and `.d`.
- Quiet compare-style instructions with `fc*` prefixes: always-false, equal, less-or-equal, less-than, not-equal, ordered, unordered-or-equal, unordered-or-less/equal, unordered-or-less-than, unordered, and unordered-or-not-equal variants.
- Signaling compare-style instructions with `fs*` prefixes: always-false, equal, less-or-equal, less-than, not-equal, ordered, and the start of unordered-or-equal.

## Dependencies

- Standard library dependencies are `<stdio.h>` for output, `<math.h>` for `isnan`, `fpclassify`, and `FP_SUBNORMAL`, and `<stdlib.h>` for `abs`/`labs`.
- The code depends on GCC/Clang-style inline assembly and MIPS64 MSA assembler mnemonics/register syntax: `$wN`, `$fN`, `$t0`, `ld.d`, `st.d`, `ctcmsa`, `cfcmsa`, `xori.b`, `copy_s.w`, `lwc1`, `ldc1`, `swc1`, and `sdc1`.
- The active helper functions and `main` body depend on `__mips_msa`; non-MSA compilation skips the visible test body but still parses macro definitions.
- The tests depend on Valgrind's test runner comparing deterministic stdout/stderr output, although the runner and expected-output files are outside this chunk.

## Risks And Edge Cases

- The approximate comparators type-pun through pointer casts such as `*(unsigned *)&p_out[2]` and `*(unsigned long *)&p_out[0]`. That is common in low-level tests but can violate strict-aliasing assumptions in ordinary optimized C.
- `withinEpsOfD` uses `unsigned long` for 64-bit bit patterns. This assumes the target ABI has 64-bit `unsigned long`, which is true for common MIPS64 ABIs but is a portability constraint.
- `abs(p_out_int - p_exp_int)` and `labs(...)` operate after unsigned subtraction has already occurred. The intended "within one representable encoding" check is visible, but wraparound near zero/sign-boundaries would be risky if exercised outside the expected subnormal cases.
- `TEST_3RF` passes `msacsr` as an input-only inline-assembly operand even though the assembly writes back through `cfcmsa %2, $1`. A stricter compiler model would use an output or read-write constraint. The global/non-optimized test context may tolerate this, but it is a modeling risk.
- The macros clobber only `$t0` and `memory`, while the inline assembly mutates MSA registers and FPU registers named by macro parameters. The test intentionally names concrete architectural registers, but the compiler is not informed about those vector/FPU register clobbers.
- The fixture arrays are accessed by byte offsets embedded in inline assembly and by C-side `data[offset / 8 + ...]` printing. The visible offset ranges stay within `dataf` and `datad`, but correctness relies on keeping offsets aligned to the packed vector layout.
- The chunk contains generated-looking repetitive invocations. Manual edits to one case can silently alter expected stdout ordering or coverage density.

## Unresolved Cross-Chunk References

- `main` does not finish in this range. Return behavior, non-MSA behavior after the `#if`, later rounding-mode sections, and any loops or final status handling must be read from later chunks.
- The `fsueq.d` block is incomplete at the chunk boundary. Line 4757 is the penultimate visible case for offset pair `144,128`; the final `fsueq.d` case and the subsequent `fsule.w` block begin after this chunk.
- Macros defined but unused here (`TEST_3RF_3`, `TEST_2RF`, reciprocal-square-root macros, and FPU/MSA register-transfer macros) require later chunks to identify their actual instruction coverage and output contracts.
- `data16[]`, `flt`, `flto`, `dbl`, and `reg` are not meaningfully exercised in this chunk. Later chunks should determine whether they support half-lane tests, register-transfer tests, or other MSA/FPU interactions.


### chunk_913edfc915ba_0002 lines 4758-9014

# Chunk Research: chunk_913edfc915ba_0002

Source path: `sources/valgrind/none/tests/mips64/msa_fpu.c`  
Line range: 4758-9014

## Scope

This chunk is a large slice of the MIPS64 MSA floating-point test driver's `main` body. It contains generated-style invocations of the file-local test macros for MSA floating-point comparisons, classification, arithmetic, exponentiation, fused multiply-add, and the beginning of fused multiply-subtract coverage.

The range starts at the final `fsueq.d` test case from a group that began in the previous chunk. It then covers complete groups for `fsule.{w,d}`, `fsult.{w,d}`, `fsun.{w,d}`, `fsune.{w,d}`, `fclass.{w,d}`, `fadd.{w,d}`, `fmul.{w,d}`, `fdiv.{w,d}`, `fsub.{w,d}`, `fexp2.{w,d}`, `fmadd.{w,d}`, and the first 388 source invocations of `fmsub.w`. It ends in the middle of the `fmsub.w` matrix; the remaining `fmsub.w` tests and later instruction groups are outside this chunk.

There are 4,253 macro invocation lines in this range: 1,801 `TEST_3RF` calls, 64 `TEST_2RF` calls, and 2,388 `TEST_3RF_3` calls. Four non-test lines are also visible: the blank/comment boundary after `fclass.d`, the `for (i = 0; i < 4; i++)` loop header, and `msacsr = i`.

## APIs And Test Surface

This chunk does not define new C functions, types, or macros. Its API surface is the executable test matrix inside `main`, mediated by macros defined earlier in the same file:

- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` is used for binary MSA FPU instructions. It loads two 128-bit vector operands from `data`, executes `instruction WD, WS, WT`, stores `WD` into the global `out`, reads MSA control/status into `msacsr`, and prints operands, result, and status.
- `TEST_2RF(instruction, data, offset, WD, WS)` is used for unary classification. It loads one vector operand, executes `instruction WD, WS`, stores `WD`, reads `msacsr`, and prints result/state.
- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` is used for fused operations where `WD` is both an input accumulator and the destination. It loads `WD`, `WS`, and `WT` from three offsets before executing the instruction, then prints all three inputs plus the result.

The data operands are the global vectors declared before `main`: `dataf` for 32-bit float lanes and `datad` for 64-bit double lanes. Offsets are byte offsets into those arrays. The `.w` groups use offsets in 8-byte steps from `0` through `72`, giving ten 128-bit windows over paired `unsigned long long` values. The `.d` groups use offsets in 16-byte steps from `0` through `144`, also giving ten vector windows. Destination/source registers range across MSA registers `w0` through `w31`, including deliberate aliasing cases such as `WD == WS == WT` to test register overlap behavior.

Visible instruction groups by line:

- 4758: final `fsueq.d` case from the preceding unordered/equal comparison group.
- 4759-5558: complete unordered comparison predicate groups `fsule`, `fsult`, `fsun`, and `fsune`, each tested for `.w` against `dataf` and `.d` against `datad`.
- 5559-5622: unary floating-point classification groups `fclass.w` and `fclass.d`, one visible source call per destination register.
- 5627-6626: rounding-sensitive binary arithmetic and exponentiation groups `fadd`, `fmul`, `fdiv`, `fsub`, and `fexp2`, each tested for `.w` and `.d`.
- 6627-8626: complete fused multiply-add groups `fmadd.w` and `fmadd.d`.
- 8627-9014: beginning of `fmsub.w`, covering accumulator offsets `0`, `8`, `16`, and part of `24`.

## Control Flow

All code in this chunk is inside `main` and under the earlier `#if defined(__mips_msa)` guard. The opening comparison and classification section is straight-line code using the current `msacsr` value initialized before this chunk.

At line 5625, the chunk starts the "Rounding mode significant" section:

1. `for (i = 0; i < 4; i++)` iterates over four MSA rounding modes.
2. `msacsr = i` seeds the control/status register value for the next macro invocation.
3. Each test macro writes `msacsr` into MSA CSR with `ctcmsa`, executes one MSA FPU instruction, reads MSA CSR back with `cfcmsa`, and prints the resulting status.
4. The source calls from `fadd.w` onward are therefore executed four times at runtime, once for each rounding mode.

The loop body is not closed in this chunk. Control continues into the next chunk with more `fmsub.w` calls and whatever subsequent rounding-sensitive tests follow before the closing brace.

## State And Invariants

- Global `out[2]` is the shared result buffer. Every macro invocation overwrites it before printing.
- Global `msacsr` is both input state and output state. Before each instruction, the macro writes the current C value to MSA CSR; after execution, it updates the C variable from hardware. In the rounding-sensitive loop, `msacsr = i` resets that state once per loop iteration before the long instruction sequence.
- Global `dataf` and `datad` are immutable test fixtures in this chunk. Their bit patterns include infinities, signed zeroes, subnormals, finite positive/negative values, quiet NaNs, and signaling NaNs. The comparison and arithmetic groups rely on those special cases to exercise flags and predicate semantics.
- `TEST_3RF` intentionally initializes `WD` from `offset1`, bit-inverts it with `xori.b`, then reloads `WS` and `WT`; this helps expose instructions that accidentally preserve destination input when they should overwrite it. `TEST_3RF_3` does not invert `WD` because fused instructions consume `WD` as an accumulator.
- The printed output is the observable contract for Valgrind's MIPS64/MSA test. Any change to order, register choice, operand offsets, format string, or `msacsr` sequencing can change expected output files.
- Register alias cases are part of the coverage, not noise. Calls where `WD`, `WS`, and/or `WT` are the same register validate operand read-before-write behavior in the emulator/JIT and on real hardware.

## Dependencies

- Earlier lines define the global fixtures (`out`, `msacsr`, `dataf`, `datad`) and the test macros. This chunk cannot compile or run independently.
- The code depends on MIPS MSA assembler support and the `__mips_msa` compile-time feature guard. The macro bodies emit MSA instructions such as `ld.d`, `st.d`, `ctcmsa`, `cfcmsa`, `xori.b`, and the tested FPU instructions.
- Standard library dependencies are inherited from the top of the file: `stdio.h` for `printf`; `math.h` and `stdlib.h` support helper logic elsewhere in the file, although the visible lines only invoke macro-generated assembly and printing.
- The surrounding Valgrind test infrastructure supplies compiler flags, target architecture selection, and expected-output comparison. The exact expected text depends on hardware or Valgrind's MSA floating-point implementation matching these instruction semantics and status flags.

## Risks

- This is generated-style coverage with thousands of nearly identical calls. Manual edits can easily create silent holes in the operand matrix, duplicate a case, or disturb output order.
- The chunk crosses a behavioral boundary at line 5625. Treating all visible calls as straight-line tests would miss that `fadd` and later groups execute once per rounding mode, while the preceding comparison/classification groups do not.
- The chunk starts mid-group and ends mid-group. A per-file summary must avoid concluding that `fsueq.d` or `fmsub.w` coverage is complete from this range alone.
- `msacsr` carries exception/status bits through long sequences within each rounding-mode iteration. A prior test can affect the printed status of later tests unless the macro or outer loop resets state exactly as intended.
- Floating-point special values in `dataf` and `datad` make behavior sensitive to NaN propagation, signaling-NaN exception flags, signed zero, infinities, subnormal handling, and rounding mode. Emulator differences here are likely to show up as output drift.
- Inline assembly constraints only clobber `t0` and `memory`; the MSA registers are named explicitly inside assembly strings. Any compiler/assembler change that mishandles those fixed registers would affect many tests at once.

## Unresolved Cross-Chunk References

- Lines before 4758 are needed for the full `fsueq.d` matrix and for the definitions of all globals/macros used here.
- The start of `main`, the `#if defined(__mips_msa)` guard, declaration of `i`, and initial `msacsr = 0` are outside the chunk.
- Lines after 9014 are needed to finish the `fmsub.w` matrix, close the rounding-mode loop, and identify later rounding-sensitive instruction groups.
- Expected output files and test runner metadata are outside this source chunk, so this report cannot verify the canonical output text or platform-specific skips.


### chunk_82cb166629a5_0003 lines 9015-12217

# Chunk Research: chunk_82cb166629a5_0003

Source: `sources/valgrind/none/tests/mips64/msa_fpu.c`
Line range: 9015-12217

## Scope Summary

This chunk is the tail of `main()` for the MIPS MSA/FPU test program. It starts in the middle of the rounding-mode-sensitive test loop opened earlier in the file, continues through the end of that loop, then runs standalone `frsqrt` tests for each rounding mode, register-overlap transfer tests between MSA vector registers and scalar FPU registers, the non-MSA fallback branch, and the final `return 0`.

The chunk contains no function or macro definitions. Its behavior is driven entirely by macro invocations defined earlier: `TEST_3RF`, `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, `TEST_MSA_FPU_REG32`, `TEST_MSA_FPU_REG64`, `TEST_FPU_MSA_REG32`, and `TEST_FPU_MSA_REG64`.

## APIs And Test Surfaces

The visible test API is a macro-based inline-assembly harness:

- `TEST_3RF_3(...)` covers destructive three-register floating-point operations where destination, source, and third operand are loaded from independent offsets before executing the instruction and printing input/result state.
- `TEST_3RF(...)` covers three-register operations with two data offsets and an initialized/inverted destination value.
- `TEST_2RF(...)` covers unary/two-register operations with a single input offset and printed output state.
- `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` execute reciprocal-square-root estimate instructions, compare against expected bit patterns through tolerance helpers, and print `PASS`/`FAIL`.
- Register transfer macros validate FPU/MSA register aliasing or overlap behavior with `swc1`, `sdc1`, `lwc1`, `ldc1`, `copy_s.w`, `ld.d`, and `st.d`.

Instruction coverage in this chunk:

- `fmsub.w` on `dataf`: 612 visible invocations, continuing a larger series that started before line 9015.
- `fmsub.d` on `datad`: 1000 invocations.
- Short fixed three-register conversion/extraction groups: `ftq.h`, `ftq.w`, `fexdo.h`, `fexdo.w`, 9 invocations each.
- Rounding-sensitive unary/vector operations, 32 invocations each for `.w` and `.d` forms: `ffint_s`, `ffint_u`, `flog2`, `frint`, `frcp`, `fsqrt`, `ftint_s`, `ftint_u`, `ftrunc_s`, `ftrunc_u`, `fexupl`, `fexupr`, `ffql`, and `ffqr`.
- `frsqrt.w` and `frsqrt.d`: 128 invocations each, organized as 32 tests per explicit `msacsr` value.
- Register overlap/aliasing groups: 32 invocations each for MSA-to-FPU 32-bit, MSA-to-FPU 64-bit, FPU-to-MSA 32-bit, and FPU-to-MSA 64-bit transfers.

## Control Flow

Lines 9015-11559 are still inside a `for (i = 0; i < 4; i++)` loop opened before this chunk. That loop sets `msacsr = i` before running rounding-mode-sensitive tests. The chunk begins mid-`fmsub.w` sequence, so the active iteration and initial `msacsr` assignment are cross-chunk context.

Within the loop, control is linear: each macro invocation emits inline assembly, stores results to global scratch state, and prints a deterministic result line. There is no branching except inside macro-expanded comparison logic for `frsqrt`, which is not reached until after the loop.

After the loop closes at line 11559, the file runs four explicit `frsqrt` blocks:

- `msacsr = 0` at line 11562, then `frsqrt.w` and `frsqrt.d` tests.
- `msacsr = 1` at line 11692, then the same shape of tests with rounding-mode-specific expected values.
- `msacsr = 2` at line 11822, then the same shape of tests.
- `msacsr = 3` at line 11952, then the same shape of tests.

Lines 12085-12212 then run register overlap tests in four contiguous register sweeps from 0 through 31. Lines 12213-12215 are the `#else`/`#endif` branch for builds without `__mips_msa`, printing `"This test requires MSA extension.\n"`. Line 12216 returns success for both the MSA and fallback paths.

## State And Data

The chunk mutates and observes global state declared earlier:

- `msacsr`: written by the enclosing rounding-mode loop and by the explicit `frsqrt` blocks, passed to `ctcmsa $1`, then updated through `cfcmsa %2, $1` inside test macros.
- `out[2]`: scratch output buffer for most macro-expanded MSA results and for FPU-to-MSA 64-bit register transfer tests.
- `frsqrt_out` and `frsqrt_exp`: union-backed scratch buffers for expected and actual `frsqrt` vector values.
- `flt`, `flto`, and `dbl`: scalar scratch locations used by register overlap tests.

Input vectors come from global arrays defined before this chunk:

- `dataf` supplies packed single-precision values, including infinities, zeros, subnormals, finite values, and NaNs.
- `datad` supplies packed double-precision values with similar special cases.
- `data16` supplies halfword-oriented packed values for conversion/extraction tests such as `fexupl.w`, `fexupr.w`, `ffql.w`, and `ffqr.w`.

Offsets are compile-time constants embedded into inline assembly memory operands. `.w` sequences generally use offsets 0 through 72 in 8-byte steps; `.d` sequences use offsets 0 through 144 in 16-byte steps where the macro expects two 64-bit lanes.

## Dependencies

This chunk depends on:

- The `__mips_msa` preprocessor environment. Without it, almost all visible test code is excluded and only the fallback message runs.
- MIPS64 assembler support for MSA instructions and register names (`$w0` through `$w31`) plus FPU register names (`$f0` through `$f31`).
- Earlier macro definitions that provide all executable behavior and all `printf` formats.
- Earlier helper functions `withinEpsOfF` and `withinEpsOfD` for `frsqrt` expected-result checks.
- Standard C library headers from earlier in the file: `stdio.h` for output, `math.h` for floating classification/Nan checks, and `stdlib.h` for `abs`/`labs`.
- The exact layout and size of `dataf`, `datad`, and `data16`; macro offsets assume enough adjacent 64-bit words to print and load 128-bit vector values.

## Risks And Edge Cases

- The chunk starts mid-loop and mid-`fmsub.w` matrix. Reading or modifying it without earlier loop context can misinterpret `msacsr` setup and the intended fourfold repetition.
- Macro-expanded inline assembly uses stringified instruction and register operands. Any typo in register arguments or offsets becomes assembly-level behavior, not C type-checked behavior.
- Several tests intentionally use overlapping registers, such as identical `WD`, `WS`, and `WT`, to exercise aliasing behavior. These are easy to mistake for duplicate or redundant generated lines.
- `frsqrt` tests use hard-coded expected bit patterns that vary by rounding mode. The values differ by one or more low bits across `msacsr` blocks; changing rounding setup or tolerance helper semantics can flip PASS/FAIL output.
- The helper comparisons and macro code rely on type-punning through pointer casts and union storage defined outside this chunk. Strict-aliasing or ABI differences could affect portability outside the intended Valgrind/MIPS test context.
- The non-MSA fallback returns `0` after printing a skip-style message, so build/test infrastructure must treat output, not exit status, as the signal that MSA coverage did not run.

## Unresolved Cross-Chunk References

- The opening of the rounding-sensitive `for (i = 0; i < 4; i++)` loop and its `msacsr = i` assignment are before this chunk; lines 9015-11559 cannot be fully understood as standalone code.
- Earlier chunks contain the start of the `fmsub.w` test matrix and all previous rounding-mode-sensitive operations (`fadd`, `fsub`, `fmul`, `fdiv`, `fmadd`, etc.) that establish the broader test pattern.
- Macro definitions, global data arrays, and tolerance helpers are outside the requested range and are required to resolve exact assembly, output formatting, and expected-result comparison semantics.
- The generated expected-output baseline for this Valgrind test is not visible in this chunk, so the exact consumer of the printed lines must be resolved elsewhere in the test suite.

