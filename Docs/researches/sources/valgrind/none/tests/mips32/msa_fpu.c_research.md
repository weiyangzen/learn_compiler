# Research: sources/valgrind/none/tests/mips32/msa_fpu.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_370c930dc36c_0001: lines 1-4757
- chunk_5ba1384086d0_0002: lines 4758-9014
- chunk_e98625fe799b_0003: lines 9015-12217

## Synthesized Findings

### chunk_370c930dc36c_0001 lines 1-4757

# Chunk Research: chunk_370c930dc36c_0001

Source path: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 1-4757

## Scope

This chunk is the opening slice of a Valgrind MIPS32 MSA/FPU test source. It defines the shared test data, global result buffers, inline-assembly test macros, and the beginning of `main()`. The visible runtime body is guarded by `#if defined(__mips_msa)`, initializes `msacsr` to zero, and then emits a long generated sequence of MSA floating-point instruction tests.

The covered `main()` range contains 4,399 visible `TEST_3RF(...)` invocations. They exercise three-register MSA floating-point operations over fixed float and double input vectors. Most instruction groups are complete 100-call sweeps; the final visible group, `fsueq.d`, is cut off at line 4757 with one remaining call on line 4758 outside this chunk.

## APIs And Data Defined

- Standard headers: `<stdio.h>` for `printf`, `<math.h>` for `isnan` and `fpclassify`, and `<stdlib.h>` for `abs`/`labs`.
- Global mutable outputs/state: `out[2]`, `msacsr`, `flt`, `flto`, `dbl`, and `reg`. These are shared by the macro-generated tests and printed as raw integer data.
- Test vectors:
  - `datad[]` stores 128-bit vector pairs of double-precision bit patterns, including infinities, signed zeroes, finite positives/negatives, tiny/subnormal-like values, qNaN, and sNaN.
  - `dataf[]` stores 128-bit vector groups of single-precision bit patterns with the same style of edge coverage.
  - `data16[]` stores halfword-style data, not consumed in this visible `TEST_3RF` sequence but likely used by later conversion/classification tests.
- `EPS` is `0.000001` and is used by reciprocal-square-root comparison helpers.
- Anonymous union globals `frsqrt_out` and `frsqrt_exp` provide shared 128-bit storage interpreted as two `unsigned long long`, two `double`, or four `float` lanes.
- Under `__mips_msa`, `withinEpsOfF()` and `withinEpsOfD()` compare approximate `frsqrt` results against expected values. They special-case NaN pairs and subnormal inputs, allowing one integer bit of tolerance for subnormal cases.
- Macro APIs defined in this chunk:
  - `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` executes a three-MSA-register instruction, stores the destination vector to `out`, captures MSA CSR, and prints destination/source vectors plus `msacsr`.
  - `TEST_3RF_3(...)` is a variant that loads destination, source, and target from three independent offsets and prints the original destination plus result.
  - `TEST_2RF(...)` executes a two-register MSA instruction and prints result/source data.
  - `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` execute approximate reciprocal-square-root instructions and print PASS/FAIL using the comparison helpers.
  - `TEST_MSA_FPU_REG32/64(...)` and `TEST_FPU_MSA_REG32/64(...)` probe register aliasing or transfer behavior between MSA vector registers and FPU registers.
- `main(int argc, char **argv)` is defined in this chunk. The parameters are unused in the visible range.

Visible instruction blocks start at these lines:

- `fmax.w` 359, `fmax.d` 459, `fmax_a.w` 559, `fmax_a.d` 659.
- `fmin.w` 759, `fmin.d` 859, `fmin_a.w` 959, `fmin_a.d` 1059.
- Ordered/condition compare families: `fcaf`, `fceq`, `fcle`, `fclt`, `fcne`, `fcor`, `fcueq`, `fcule`, `fcult`, `fcun`, `fcune` from lines 1159-3259.
- Signaling compare families: `fsaf`, `fseq`, `fsle`, `fslt`, `fsne`, `fsor`, `fsueq` from lines 3359-4757.

## Control Flow

The top-level flow is macro-generated and linear:

1. Global test vectors and macro definitions are compiled for all targets, but the MSA-specific helper functions and `main()` body are conditional on `__mips_msa`.
2. `main()` enters the `__mips_msa` block, declares `int i`, sets `msacsr = 0`, and comments that the rounding mode is not significant for this section.
3. Each `TEST_3RF` call expands to inline assembly that:
   - writes the current `msacsr` value into MSA control register `$1` with `ctcmsa`;
   - loads a 128-bit source vector from `data + offset1` into destination register `WD`;
   - inverts `WD` with `xori.b` to make stale destination contents visible if the tested instruction fails to overwrite lanes;
   - reloads `WS` from `offset1` and `WT` from `offset2`;
   - executes the requested MSA instruction string;
   - stores `WD` into global `out`;
   - reads MSA CSR `$1` back into `msacsr` with `cfcmsa`;
   - prints the result and operands.
4. The generated calls sweep input offsets in a regular grid. `.w` blocks use `dataf` offsets `0, 8, ..., 72`, giving ten 128-bit source vectors. `.d` blocks use `datad` offsets `0, 16, ..., 144`, also giving ten source vectors.
5. Each completed instruction group covers a 10-by-10 pairing of `offset1` and `offset2`, with varied MSA register selections including aliasing cases such as identical destination/source/target registers.

There are no loops in the visible generated test sequence despite the regular structure. The only branch-like behavior in this chunk is compile-time conditional compilation and PASS/FAIL conditionals inside the `frsqrt` macros, which are defined here but not invoked within lines 1-4757.

## State And Data Effects

- `out[0]` and `out[1]` are overwritten by every visible `TEST_3RF` invocation with the 128-bit destination vector produced by the tested instruction.
- `msacsr` is both input and output for every visible invocation. It is initialized to zero before the sequence, loaded into the MSA control register before each instruction, and overwritten with the post-instruction control status after each instruction.
- `datad`, `dataf`, and `data16` are read-only test fixtures in normal execution, though they are not declared `const`.
- The inline assembly clobbers `$t0` and `memory`. It also mutates MSA vector registers named by the macro call, but those registers are not visible to C except through stores to `out` or the FPU/MSA transfer macros.
- `flt`, `flto`, `dbl`, `reg`, `frsqrt_out`, and `frsqrt_exp` are defined in this chunk but not modified by the visible `TEST_3RF` calls. Later chunks likely use them through the other macro families.
- The output stream is a key test artifact: each macro prints deterministic text containing instruction name, register operands, raw vector values, and `msacsr`. Valgrind tests commonly compare this output against expected reference files.

## Dependencies

- Requires a MIPS toolchain with MSA assembler support. The inline assembly uses MIPS/MSA instructions and registers such as `ld.d`, `st.d`, `xori.b`, `ctcmsa`, `cfcmsa`, `$w0`-`$w31`, and `$f0`-`$f31`.
- Runtime execution of the main test body requires `__mips_msa`; otherwise the guarded body is skipped later in the file.
- Depends on C library math classification behavior for `isnan()` and `fpclassify()` in the `frsqrt` helpers.
- Depends on the exact layout and alignment of `unsigned long long` arrays when used as vector load sources. Offsets are byte offsets embedded into assembly addressing and are also reused in C indexing for printed operands.
- The source belongs to `sources/valgrind/none/tests/mips32`, so its observable behavior is likely tied to Valgrind's MIPS32 none/tests build rules and expected-output harness, though those harness files are outside this chunk.

## Risks And Invariants

- The inline assembly macro strings are architecture-specific and brittle. Register names are produced by preprocessor stringification, so changing macro argument spelling directly changes assembler operands.
- `TEST_3RF` assumes each tested instruction fully writes its destination lanes. The deliberate `xori.b` poisoning of `WD` before reloading `WS` is an invariant that helps reveal partial writes or incorrect destination handling.
- Input offsets must stay compatible with the data arrays and vector widths. `.w` calls use offsets divisible by 8 because `dataf` stores two 32-bit lanes per 64-bit word; `.d` calls use offsets divisible by 16 for pairs of doubles.
- The C code type-puns through pointer casts in the `frsqrt` comparison helpers, for example treating `unsigned long long*` data as `float*` or `double*` and reading float/double bit patterns through integer pointers. This is common in low-level tests but is sensitive to strict-aliasing assumptions, endianness, and word size.
- `withinEpsOfD()` uses `unsigned long` for 64-bit bit comparisons; this assumes the target ABI has a 64-bit `unsigned long`. On a 32-bit ABI, that would not faithfully hold a double bit pattern.
- NaN and subnormal behavior is explicitly part of the test surface. Host/compiler changes that canonicalize NaNs, flush subnormals, or alter floating classification could change expected output or PASS/FAIL behavior.
- `msacsr` is reused across calls after being read back from the previous instruction. Because it is not reset inside each macro call, exception/status bits may accumulate unless the architecture or instruction sequence clears them as intended.
- The generated register choices intentionally include aliasing between destination and sources. Simplifying them to a smaller pattern could miss hazards in Valgrind's MSA instruction implementation.

## Unresolved Cross-Chunk References

- The requested range ends before line 4758, the final `fsueq.d` call for offsets `144, 144`. The `fsueq.d` block is therefore incomplete in this chunk.
- `main()` continues after this range with `fsule.w` beginning at line 4759 and many additional MSA/FPU instruction families. The closing `#else`, `#endif`, and function return behavior are outside this chunk.
- `TEST_3RF_3`, `TEST_2RF`, `TEST_2RF_FRSQRT_W`, `TEST_2RF_FRSQRT_D`, and the MSA/FPU register-transfer macros are defined here but their invocation patterns are outside the visible range.
- `data16[]` and `reg` are defined here but have no visible use in lines 1-4757.
- Expected output files, Makefile integration, and any Valgrind-specific test annotations are outside this chunk, so the exact pass/fail oracle for the printed `TEST_3RF` lines cannot be verified here.


### chunk_5ba1384086d0_0002 lines 4758-9014

# Chunk Research: chunk_5ba1384086d0_0002

Source path: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 4758-9014

## Scope

This chunk is a large middle slice of `main()` in the MIPS MSA/FPU test program. It contains generated-style test invocations only; it does not define new C functions, types, macros, or data arrays. The visible calls exercise MIPS MSA floating-point vector instructions through the file-level test macros defined earlier.

The slice starts at the final visible `fsueq.d` invocation from a preceding comparison group and then covers complete groups for `fsule`, `fsult`, `fsun`, `fsune`, `fclass`, `fadd`, `fmul`, `fdiv`, `fsub`, `fexp2`, and `fmadd`. It ends in the middle of the `fmsub.w` group.

## APIs Exercised

The chunk uses three local macro APIs:

- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` for three-register MSA operations. It loads two 128-bit vector operands from `data`, executes the named MSA instruction, stores the destination vector in global `out`, reads `msacsr`, and prints operands, result, and status.
- `TEST_2RF(instruction, data, offset, WD, WS)` for two-register MSA operations. In this chunk it is used only for `fclass.w` and `fclass.d`.
- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` for fused three-register tests where the destination register is also initialized from a third data offset before the instruction runs. It prints the initial destination operand as well as source operands, result, and `msacsr`.

The instruction coverage visible in this line range is:

- One trailing `TEST_3RF("fsueq.d", ...)` at line 4758.
- 100 calls each for `fsule.w`, `fsule.d`, `fsult.w`, `fsult.d`, `fsun.w`, `fsun.d`, `fsune.w`, and `fsune.d`.
- 32 calls each for `fclass.w` and `fclass.d`.
- Inside the rounding-mode loop, 100 calls each for `fadd.w`, `fadd.d`, `fmul.w`, `fmul.d`, `fdiv.w`, `fdiv.d`, `fsub.w`, `fsub.d`, `fexp2.w`, and `fexp2.d`.
- Inside the same loop, 1000 calls each for `fmadd.w` and `fmadd.d`.
- The first 388 visible calls for `fmsub.w`; that group continues after this chunk.

All instruction names are passed as string literals to inline assembly through the macros. The operand data sources are the global `dataf` array for `.w` single-precision lanes and the global `datad` array for `.d` double-precision lanes.

## Control Flow

The chunk is straight-line macro expansion inside `main()` except for the inherited rounding-mode loop that begins just before the arithmetic groups. The comparison and classification tests at the beginning of this slice run with the current `msacsr` value set earlier in `main()`, which is initialized to zero before the non-rounding-sensitive instruction batches.

After the `fclass.d` group, the surrounding function enters `for (i = 0; i < 4; i++)`. At each iteration it assigns `msacsr = i`, then runs the floating arithmetic and fused arithmetic test matrices. Therefore every `fadd`, `fmul`, `fdiv`, `fsub`, `fexp2`, `fmadd`, and visible `fmsub.w` invocation in this chunk is executed once per rounding-mode value 0 through 3 at runtime.

Each macro invocation expands to inline MSA assembly with no C-level branching. The effective per-test flow is: set MSA control/status from `msacsr`, load vector registers from `dataf` or `datad`, optionally initialize/clobber the destination register, execute the target instruction, store the result to `out`, read back `msacsr`, and print one formatted line.

## State And Data Effects

The main mutable state touched by this chunk is:

- `msacsr`: used as both input and output to the inline assembly. Comparison/classification tests inherit the prior zero value; arithmetic/fused tests are run under all four low rounding-mode values via the loop.
- `out[2]`: overwritten by every `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` invocation with the destination MSA vector result.
- MSA vector registers `w0` through `w31`: individual invocations use many different destination and source register combinations. Some calls intentionally alias destination and source registers, such as `w14, w14, w14`, to test read/write hazards and in-place behavior.
- Standard output: each macro emits a deterministic textual trace containing instruction name, register operands, source data words, result words, and `msacsr`.

The data arrays are read-only in this chunk. Offsets for `.w` tests range over byte offsets such as 0 through 72 in `dataf`, giving 128-bit windows over packed single-precision values that include infinities, signed zeros, subnormals, normal finite values, quiet NaNs, and signaling-NaN encodings. Offsets for `.d` tests range over 0 through 144 in `datad`, giving 128-bit windows over double-precision pairs with analogous edge cases.

## Dependencies

This chunk depends on earlier file content for all executable meaning:

- Global arrays `dataf` and `datad` provide packed input bit patterns.
- Global `out` and `msacsr` are the shared result/status state used by the macros.
- Macro definitions for `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` supply the inline assembly, MSA control/status access, register loads/stores, and printf formatting.
- The enclosing `#if defined(__mips_msa)` in `main()` means this code only compiles on toolchains that expose MIPS MSA assembler support.
- The inline assembly depends on MIPS register names, MSA vector register syntax, `ctcmsa`, `cfcmsa`, `ld.d`, `st.d`, and the tested MSA FPU instructions.
- Runtime output depends on `printf` from `<stdio.h>`.

No external Valgrind helper API is called directly in this chunk; this is a standalone instruction-output test source that Valgrind's test harness can compile and compare.

## Risks And Invariants

- The chunk is highly repetitive and generated-looking. A single wrong instruction literal, offset, or register operand would still compile but could silently reduce coverage or change expected output.
- The line range crosses logical group boundaries. It starts with only the final `fsueq.d` test and ends before the rest of `fmsub.w`; chunk-local counts are not full-file totals.
- Register alias cases are intentional. Simplifying repeated calls or normalizing operands could remove coverage for destination/source overlap behavior.
- Offset choices are part of the test matrix. `.w` offsets are 8-byte stepped over `dataf`, while `.d` offsets are 16-byte stepped over `datad`; changing this relationship would alter lane alignment and input pairing.
- The arithmetic groups rely on the active `msacsr` loop. Moving calls outside the loop or changing `msacsr` handling would lose rounding-mode coverage.
- Many inputs include NaN, infinity, signed zero, and subnormal encodings. These are important for exception/status behavior, unordered comparisons, classification results, and Valgrind MSA emulation fidelity.
- The inline assembly clobber lists are inside the macros rather than visible in this chunk. Any compiler or assembler portability issue must be resolved at the macro-definition level, not in these call sites.

## Unresolved Cross-Chunk References

- Lines before 4758 contain the beginning of `main()`, the initial `msacsr = 0`, earlier non-rounding-sensitive groups such as `fmax`, `fmin`, comparison groups before `fsueq.d`, and nearly all of the `fsueq.d` group.
- The `TEST_3RF`, `TEST_2RF`, and `TEST_3RF_3` macro definitions are above this chunk. Their inline assembly bodies determine the exact side effects and output format.
- The `for (i = 0; i < 4; i++)` statement and `msacsr = i` assignment are visible near the start of this chunk's arithmetic section but conceptually belong to the larger rounding-sensitive region that continues beyond line 9014.
- Lines after 9014 continue the `fmsub.w` matrix, likely proceed into additional fused or conversion instruction groups, close the rounding-mode loop, and eventually close `main()` and the `__mips_msa` conditional.
- The full expected-output contract is not visible in this source chunk. It depends on the surrounding Valgrind test metadata and any checked-in expected stdout/stderr files for this MIPS32 MSA test.


### chunk_e98625fe799b_0003 lines 9015-12217

# Chunk Research: chunk_e98625fe799b_0003

Source: `sources/valgrind/none/tests/mips32/msa_fpu.c`
Line range: 9015-12217

## Scope

This chunk is the tail of `main()` for the MIPS MSA/FPU test program. It continues a large generated-style sequence of inline-assembly test macro invocations under `#if defined(__mips_msa)`, then closes with the non-MSA fallback message and `return 0`.

The chunk starts mid-sweep in the `fmsub.w` cases, so its first visible statement depends on earlier lines for the beginning of that instruction group and for the surrounding `main()` state setup.

## APIs and Macro Surfaces

The chunk does not define new functions or types. It consumes file-local test macros defined earlier:

- `TEST_3RF_3(instruction, data, offset1, offset2, offset3, WD, WS, WT)` drives ternary MSA floating-point operations. In this chunk it covers `fmsub.w` and `fmsub.d`, loading destination/source/target vector registers from offsets in `dataf` or `datad`, executing the instruction, storing the destination register to global `out`, reading `msacsr`, and printing operands/result/status.
- `TEST_3RF(instruction, data, offset1, offset2, WD, WS, WT)` drives three-register operations where the destination is initialized by loading and bit-inverting an input lane before the actual instruction. In this chunk it is used for `ftq.h`, `ftq.w`, `fexdo.h`, and `fexdo.w`.
- `TEST_2RF(instruction, data, offset, WD, WS)` drives two-register operations, loading one vector input from `data`, executing the instruction, storing `WD` to `out`, and printing result plus `msacsr`.
- `TEST_2RF_FRSQRT_W(...)` and `TEST_2RF_FRSQRT_D(...)` are specialized two-register `frsqrt` checks. They seed `frsqrt_exp`, execute `frsqrt.w` or `frsqrt.d`, store into `frsqrt_out`, compare against expected bit patterns with `withinEpsOfF` or `withinEpsOfD`, and print `PASS` or `FAIL`.
- `TEST_MSA_FPU_REG32/64(WS)` and `TEST_FPU_MSA_REG32/64(WS)` exercise overlap/alias behavior between MSA vector register names `$wN` and scalar FPU register names `$fN`.

The chunk depends on globals declared before the range: `out[2]`, `msacsr`, `flt`, `flto`, `dbl`, `dataf`, `datad`, `data16`, `frsqrt_out`, and `frsqrt_exp`. It also depends on helper functions `withinEpsOfF` and `withinEpsOfD` for the `frsqrt` pass/fail checks.

## Instruction Coverage

Observed invocation counts in this line range:

- `TEST_3RF_3("fmsub.w", ...)`: 612 calls, lines 9015-9626. This is a continuation from a previous chunk.
- `TEST_3RF_3("fmsub.d", ...)`: 1000 calls, lines 9627-10626.
- `TEST_3RF("ftq.h", ...)`: 9 calls, lines 10627-10635.
- `TEST_3RF("ftq.w", ...)`: 9 calls, lines 10636-10644.
- `TEST_3RF("fexdo.h", ...)`: 9 calls, lines 10645-10653.
- `TEST_3RF("fexdo.w", ...)`: 9 calls, lines 10654-10662.
- `TEST_2RF(...)`: 896 calls across conversions, extraction, reciprocal/log/sqrt, and rounding/conversion instructions, lines 10663-11558.
- `TEST_2RF_FRSQRT_W("frsqrt.w", ...)`: 128 calls, lines 11563-12015.
- `TEST_2RF_FRSQRT_D("frsqrt.d", ...)`: 128 calls, lines 11627-12079.
- MSA/FPU overlap macros: 128 calls total, lines 12085-12212.

The `TEST_2RF` instruction groups are 32 calls each for `.w` and `.d` variants where present:

- Integer-to-floating conversion: `ffint_s.w`, `ffint_s.d`, `ffint_u.w`, `ffint_u.d`.
- Unary floating operations: `flog2.w`, `flog2.d`, `frint.w`, `frint.d`, `frcp.w`, `frcp.d`, `fsqrt.w`, `fsqrt.d`.
- Floating-to-integer conversion: `ftint_s.w`, `ftint_s.d`, `ftint_u.w`, `ftint_u.d`, `ftrunc_s.w`, `ftrunc_s.d`, `ftrunc_u.w`, `ftrunc_u.d`.
- Half/single-lane expansion/extraction-like operations: `fexupl.w`, `fexupl.d`, `fexupr.w`, `fexupr.d`, `ffql.w`, `ffql.d`, `ffqr.w`, `ffqr.d`.

## Control Flow

There are no loops in this chunk; control flow is a straight-line sequence of macro expansions inside `main()`.

Each macro expands into an inline assembly block followed by a `printf` or pass/fail branch. For most instruction groups, the program prints raw result vectors and the current `msacsr`. For `frsqrt`, the macros compare actual output against literal expected values and print `PASS`/`FAIL`.

The `msacsr` rounding/control state is changed explicitly in the `frsqrt` section:

- The first visible `frsqrt` block begins at line 11563 and uses whatever `msacsr` value was established before the chunk-local `msacsr = 1` assignment. The start of this control context is outside this chunk.
- `msacsr = 1` appears immediately before the `frsqrt` calls beginning at line 11693.
- `msacsr = 2` appears at line 11822.
- `msacsr = 3` appears at line 11952.

After `frsqrt`, the program runs register overlap tests, then exits the MSA-enabled branch. If the file is compiled without `__mips_msa`, the `#else` branch at lines 12213-12214 prints `This test requires MSA extension.`. `main()` returns `0` at line 12216 regardless of branch.

## State and Data Flow

The main data sources are global vectors:

- `dataf`: single-precision test payloads, including finite values, signed zeros, infinities, subnormals, qNaN, and sNaN.
- `datad`: double-precision test payloads with similar edge values.
- `data16`: packed half-precision-like payloads used by `fexupl.w` and `fexupr.w`.

The macro invocations choose byte offsets into these arrays. Common offset grids are `0..72` for `dataf` and `data16` and `0..144` for `datad`, matching 128-bit vector loads with adjacent 64-bit words printed from the selected offset.

Global output state is reused:

- `out[0]`/`out[1]` receive most vector results via `st.d`.
- `msacsr` is both input to `ctcmsa $1, %2` and output from `cfcmsa %2, $1` inside test macros, so it carries status/control bits between calls unless overwritten by explicit assignments.
- `frsqrt_exp` is assigned expected result halves before each `frsqrt` call; `frsqrt_out` receives actual output.
- `flt`, `flto`, and `dbl` are scratch scalar values for MSA/FPU register alias tests.

The inline assembly clobbers `$t0` and `memory`, but it does not list MSA/FPU registers as C clobbers; the tests intentionally use literal MSA/FPU register names in the assembly template.

## Dependencies

Compile-time dependency:

- The substantive path requires `__mips_msa`. Without it, this chunk only emits the fallback message and returns.

Runtime/architecture dependencies:

- MIPS MSA instructions including `ctcmsa`, `cfcmsa`, `ld.d`, `st.d`, `xori.b`, `copy_s.w`, `ldi.b`, and the tested floating-point instructions.
- MIPS FPU load/store instructions `lwc1`, `swc1`, `ldc1`, and `sdc1` for overlap tests.

Library dependencies:

- `printf` from `<stdio.h>`.
- `isnan`/`fpclassify` and `FP_SUBNORMAL` from `<math.h>` through the earlier `withinEpsOfF`/`withinEpsOfD` helpers.
- `abs`/`labs` from `<stdlib.h>` through those helpers.

## Risks and Edge Cases

- The chunk begins mid-`fmsub.w` coverage. Any merged per-file report must account for the missing start of the `fmsub.w` matrix in the previous chunk.
- `msacsr` is stateful. Most macros read back and print modified `msacsr`; later tests may inherit exception/status bits unless the earlier code or explicit assignments clear them. The precise starting `msacsr` for the first visible line is outside this chunk.
- The `frsqrt` tests are sensitive to rounding/control mode. Expected constants differ by `msacsr` setting, often by one least-significant bit, and the helper functions allow epsilon/NaN/subnormal tolerance rather than strict full-vector bit equality.
- The macros type-pun data and output storage through `float*`, `double*`, and integer pointers. This is conventional for this low-level test, but it depends on target ABI size/alignment/endian behavior matching the expected output format.
- Register overlap tests intentionally rely on architecture-specific aliasing between `$wN` and `$fN`. Results may vary on toolchains or simulators that model MSA/FPU register files differently.
- The inline assembly omits explicit MSA/FPU register clobbers because registers are part of the operand text rather than C operands. Optimizer interaction is mitigated by `volatile` and `memory`, but correctness still depends on compiler support for these MIPS register names and assembler syntax.

## Unresolved Cross-Chunk References

- The opening context for `main()`, initial `msacsr = 0`, local variable declaration `int i`, and many earlier instruction groups are outside this chunk.
- The first 388 calls of the `fmsub.w` matrix are outside this chunk; this chunk only contains the remainder.
- The comment or assignment immediately before the first `frsqrt` block is outside the local slice, so the exact intended `msacsr` label for lines 11563-11691 must be resolved from the previous chunk.
- Definitions of all macros and helpers are above the chunk. This report used those earlier definitions only to interpret the visible invocations.

