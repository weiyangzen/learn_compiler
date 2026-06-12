# Research: sources/valgrind/none/tests/arm/neon64.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5f32f2b733db_0001: lines 1-4193
- chunk_c780e4cf8790_0002: lines 4194-4748

## Synthesized Findings

### chunk_5f32f2b733db_0001 lines 1-4193

# Chunk Research: chunk_5f32f2b733db_0001

Source path: `sources/valgrind/none/tests/arm/neon64.c`  
Line range: 1-4193

## Scope

This chunk contains the top-level compile notes, includes, ARM/Thumb FPSCR helper macros, the complete macro harness used to generate inline NEON/VFP assembly tests, and the beginning of `main`. The `main` body is a long straight-line sequence of generated tests and is not complete in this chunk: line 4193 cuts off inside the `VPMIN (fp)` section.

## APIs And Entry Points

- `static inline unsigned int f2u(float x)` converts a `float` bit pattern to `unsigned int` with a local union. It is used throughout floating-point test cases to feed exact IEEE-754 encodings into integer assembly operands.
- `const unsigned int mem[]` is a fixed 16-word byte-pattern fixture used by many macros as a deterministic source for vector loads and table-lookup operand setup.
- `int main(int argc, char **argv)` is the only runtime entry point visible in this chunk. The parameters are unused. It emits section banners and invokes test macros in sequence.
- The harness API is macro-based, not function-based. Important macro families:
  - `TESTINSN_imm` tests immediate vector operations.
  - `TESTINSN_un`, `TESTINSN_un_q`, `TESTINSN_bin`, `TESTINSN_bin_q`, and `TESTINSN_bin_f` cover unary, saturating/FPSCR-reporting unary, binary, saturating/FPSCR-reporting binary, and FP accumulator-initialized binary instructions.
  - `TESTINSN_core_to_scalar` and `TESTINSN_scalar_to_core` cover ARM core register and vector scalar lane transfers.
  - `TESTINSN_VLDn`, `TESTINSN_VSTn`, `TESTINSN_VLDn_WB`, `TESTINSN_VSTn_WB`, `TESTINSN_VLDn_RI`, and `TESTINSN_VSTn_RI` cover structured loads/stores with no writeback, immediate writeback, and register-increment post-index forms.
  - `TESTINSN_tbl` and wrappers `TESTINSN_tbl_1` through `TESTINSN_tbl_4` cover `VTBL`/`VTBX` table lookup variants.
  - `TESTINSN_dual` covers two-register permutation/swap operations such as `VZIP`, `VUZP`, `VTRN`, and `VSWP`.
  - `TESTINSN_2reg_shift` is inside `#if 0`, so it is currently dead code.

## Control Flow

The chunk has no dynamic branching in active code. `main` is straight-line: each section does `fflush(stdout)`, prints a banner, and expands many inline assembly test blocks. Each macro expansion generally has one or two independent assembly executions:

- Most unary and binary macros first synthesize operands with `vdup`, then repeat with at least one operand loaded from `mem` via `vldmia`. This gives both immediate/duplicated and memory-sourced coverage for the same instruction string.
- Saturating macros reset FPSCR through `MOVE_to_FPSCR_from_R4`, execute the instruction, read FPSCR back through `MOVE_to_R4_from_FPSCR`, and print the resulting status word.
- Load/store macros initialize output registers or memory, execute a `vld*`/`vst*` instruction, store resulting vector registers or post-index addresses, then print values and pointer deltas.
- Table and dual-register macros similarly prepare vector registers, execute one instruction, store vector results, and print them.

The chunked `main` sections visible here cover:

- Immediate/register moves and bitwise/logical operations: `VMOV`, `VMVN`, `VORR`, `VBIC`, `VAND`, `VORN`, `VEOR`, `VBSL`, `VBIT`, `VBIF`, `VEXT`.
- Integer arithmetic, comparisons, saturating operations, shifts, and rounding shifts: `VADD`, `VSUB`, `VHADD`, `VHSUB`, `VQADD`, `VQSUB`, `VRHADD`, `VCGT`, `VCGE`, `VSHL`, `VQSHL`, `VQSHLU`, `VQRSHL`, `VRSHL`, `VMAX`, `VMIN`, `VABD`, `VABA`, `VTST`, `VCEQ`.
- Multiply/accumulate families, including scalar-lane forms: `VMLA`, `VMLS`, `VMUL`, `VQDMULH`, `VQRDMULH`.
- Immediate shifts and insertions: `VRSHR`, `VRSRA`, `VSHR`, `VSRA`, `VSRI`, `VSLI`, `VSHL`, `VSHRN`, `VRSHRN`, `VQSHRN`, `VQSHRUN`, `VQRSHRN`, `VQRSHRUN`.
- Core/scalar lane moves, structured `VLD1` through `VLD4` and `VST1` through `VST4` in no-writeback, writeback, and register-increment forms.
- Narrowing, absolute value, count/leading sign/zero, pairwise add/accumulate, zip/unzip/transpose/swap, byte reverse, and table lookup operations.
- Floating-point arithmetic and conversion coverage begins in this chunk and includes `VADD`, `VSUB`, `VMUL`, scalar-lane `VMUL`, `VMLA`, `VMLS`, `VABD`, `VPADD`, `VCVT`, `VMAX`, `VMIN`, `VPMAX`, and the start of `VPMIN`.

## State And Data

- Global immutable fixture: `mem[]` contains ascending byte patterns from `0x03020100` through `0x3f3e3d3c`.
- Local macro state is stack-allocated: mostly `unsigned int out[2]`, `out1[2]`, `out2[2]`, or `out[9]` buffers; `fpscr`; and temporary `addr` values.
- Inline assembly directly mutates NEON/VFP registers named by macro arguments and sometimes ARM core registers such as `r0`, `r1`, `r2`, `r3`, `r4`, `r5`, `r6`, `r8`, and `r9`.
- `r4` is a recurring scratch register, especially for FPSCR transfer and for preserving/restoring pointer values in load/store macros.
- Output is entirely `stdout` text. There is no internal assertion mechanism in this chunk; correctness is determined by comparing printed results against expected output elsewhere in the test suite.
- FPSCR state is intentionally controlled only for `_q` macros. Non-saturating and most FP tests do not explicitly reset or report FPSCR.

## Dependencies

- Standard C headers: `<stdio.h>` for `printf`/`fflush`, `<string.h>` for `memset`, and `<math.h>` for `NAN` and `INFINITY`.
- Compiler and assembler dependencies are ARM-specific: the file expects GCC-style inline assembly, ARM/Thumb encoding differences, NEON/VFP registers, and instruction syntax accepted by the ARM assembler.
- Compile comments specify `-mcpu=cortex-a8 -mfpu=neon -mfloat-abi=softfp`, with either `-marm` or `-mthumb`.
- The FPSCR move macros use raw `.word` encodings for `vmsr FPSCR, r4` and `vmrs r4, FPSCR`, with distinct encodings for ARM and Thumb.
- This file is likely consumed by Valgrind's `none/tests/arm` test infrastructure outside this chunk, where expected output and target-run configuration are maintained.

## Risks And Fragile Points

- The code is architecture-locked. It will not compile or run on non-ARM targets or ARM builds without NEON/VFP assembler support.
- Inline assembly constraints are delicate. Many macros pass vector/core register names as clobbers via stringification and also use fixed registers such as `r4`; any compiler, ABI, or optimization change can expose constraint issues.
- Some macros use pointer arithmetic cast through `int`, for example printed `delta` values. That is acceptable for historical 32-bit ARM tests but is not portable to wider pointer targets.
- `f2u` relies on union type-punning. This is common in C test code but can be a portability concern under strict interpretations.
- The test harness prints observed values rather than asserting them. Failures depend on external expected-output comparison, so local behavior is silent if run without that harness.
- The active code frequently passes negative values to `unsigned int`-typed macro parameters and operands, intentionally relying on two's-complement bit patterns.
- The visible `VLD4` banners say `multiple 3-elements` in several places although the instructions are `VLD4`; this looks like a label typo rather than behavioral logic.
- At least one section banner for `vqmovun` says `VQMOVN`; again probably a label typo, but output-stability matters for Valgrind tests.

## Unresolved Cross-Chunk References

- `main` does not end in this chunk. The following chunk must cover the rest of `VPMIN (fp)`, later FP reciprocal/sqrt/comparison sections, final `return`, and any trailing file-level code.
- Because this chunk ends at line 4193, the `VPMIN (fp)` section is incomplete here. Lines after 4193 supply the remaining `vpmin.f32` edge cases, including likely zero, subnormal-adjacent, NaN, and infinity combinations matching the preceding `VPMAX`, `VMAX`, and `VMIN` patterns.
- Expected output files, test driver metadata, and Valgrind harness integration are not visible in this chunk. The meaning of printed output stability must be resolved by neighboring test-suite files.
- No final per-file summary is written here; this report covers only `chunk_5f32f2b733db_0001`.


### chunk_c780e4cf8790_0002 lines 4194-4748

# Chunk Research: chunk_c780e4cf8790_0002

Source path: `sources/valgrind/none/tests/arm/neon64.c`
Line range: 4194-4748

## Scope

This chunk is the final slice of `neon64.c` and sits inside `main()`. It continues the floating-point NEON instruction test sequence, beginning mid-`VPMIN` block and ending with `return 0;` and the closing brace of `main`.

The visible code is a generated-style test list rather than algorithmic application logic. It emits section banners with `fflush(stdout)` and `printf()`, then expands `TESTINSN_bin` or `TESTINSN_un` macros for individual ARM NEON/VFP instructions. Each macro instance assembles one instruction string, initializes NEON D registers with scalar values or memory fixtures, executes the instruction through inline assembly, stores the resulting destination register words, and prints the observed result.

## APIs And Entry Points

- The only function body visible in this chunk is the tail of `main(int argc, char **argv)`, whose signature starts earlier at line 638.
- The chunk uses `TESTINSN_bin(instruction, QD, QM, QMtype, QMval, QN, QNtype, QNval)` for binary/vector pair operations. The macro is defined earlier and runs two variants per call: one with duplicated scalar operands in both lanes, and one where the first source register is loaded from the global `mem[]` fixture while the second source is duplicated from the argument value.
- The chunk uses `TESTINSN_un(instruction, QD, QM, QMtype, QMval)` for unary operations and comparisons against immediate zero. This macro also runs two variants per call: duplicated scalar input and memory-loaded register input.
- It uses `f2u(float)` from the top of the file to convert C floating constants, `NAN`, and infinities into raw 32-bit words passed through `vdup.i32`.
- It depends on standard `fflush(stdout)` and `printf()` output APIs, plus inline ARM assembly emitted by the macros.

The instruction coverage visible in this range includes:

- Tail of `vpmin.f32` tests from lines 4194-4227.
- `vrecpe.u32` and `vrecpe.f32` reciprocal-estimate tests from lines 4230-4259.
- `vrecps.f32` reciprocal-step tests from lines 4261-4302.
- `vabs.f32` tests from lines 4304-4333.
- `vcgt.f32`, `vcge.f32`, `vacgt.f32`, `vacge.f32`, and `vceq.f32` pairwise comparison tests from lines 4335-4593.
- `vceq.f32 #0`, `vcgt.f32 #0`, `vclt.f32 #0`, `vcge.f32 #0`/`vcle.f32 #0`, and `vcle.f32 #0` unary comparison-against-zero tests from lines 4595-4658.
- `vneg.f32` tests from lines 4660-4671.
- `vrsqrts.f32` reciprocal-square-root-step tests from lines 4673-4714.
- `vrsqrte.f32` reciprocal-square-root-estimate tests from lines 4716-4745.

## Control Flow

Control flow is linear. There are no local branches, loops, or error paths in this chunk. For each section:

1. `fflush(stdout)` flushes prior output.
2. `printf("---- ... ----\n")` emits a banner naming the instruction family.
3. A sequence of `TESTINSN_*` macro calls executes concrete register/value combinations.
4. The chunk ends by returning `0` from `main`.

The macro expansions hide most of the operational control flow. Each `TESTINSN_bin` and `TESTINSN_un` invocation expands into two independent inline assembly test blocks and two result-printing calls. This means the visible call count understates runtime output: every macro invocation produces two execution/result lines.

## State And Data Effects

- The chunk mutates no named C state from this line range other than stack-local arrays inside macro expansions.
- NEON D registers named in each test (`d0` through `d31` in selected cases) are explicitly clobbered by inline assembly constraints inside the macros.
- The output stream is the main persistent side effect. Every test prints destination register words and operand metadata in hexadecimal.
- The global `mem[]` fixture defined earlier is read by the second half of each macro expansion to seed vector source data with a fixed byte pattern.
- `f2u()` preserves exact IEEE-754 bit patterns for ordinary floats, NaNs, positive/negative infinity, signed zero, and manually supplied integer bit patterns.
- Floating-point compare operations produce all-ones/all-zeroes lane masks in the destination register; reciprocal/rsqrt estimate and step instructions produce approximation-dependent floating-point bit patterns.
- The inline assembly macros use `"memory"` clobbers and write to local `out[2]` buffers before printing `out[1]` and `out[0]`, so printed lane order is intentionally high word then low word.

## Dependencies

- ARM/Thumb NEON toolchain support is required. The file header documents builds with `-mcpu=cortex-a8 -mfpu=neon -mfloat-abi=softfp` and either `-marm` or `-mthumb`.
- The compiler must accept GNU C inline assembly, ARM NEON mnemonics, D-register clobbers, and `vdup`, `vldmia`, `vstmia`, `vmov.i8`, reciprocal-estimate, comparison, and absolute/negate mnemonics used in the instruction strings.
- `<stdio.h>` supplies `printf()` and `fflush()`. `<math.h>` supplies `NAN` and `INFINITY`. `<string.h>` is included earlier for other test macros, though this specific chunk does not visibly call it outside macro definitions.
- Earlier file definitions provide `mem[]`, `f2u()`, `TESTINSN_un`, and `TESTINSN_bin`.
- Runtime correctness depends on execution on ARM hardware or an emulator/translator that implements these NEON instructions. In Valgrind context, this file is a guest-instruction behavior test and its output is the observable contract.

## Risks And Invariants

- The chunk starts mid-`VPMIN` section, so the full `vpmin.f32` test set and banner are in the previous chunk. Any merged report must combine both pieces before treating `VPMIN` coverage as complete.
- `TESTINSN_un` and `TESTINSN_bin` rely on statement-like macro expansion with local variable names and inline assembly. Adding tests with unsupported register combinations or malformed instruction strings will fail at assembly time rather than compile-time type checking.
- Several tests intentionally pass raw integer bit patterns such as `7`, `1 << 31`, `(1U << 31) +/- 1`, `0x30a0bcef`, and huge decimal constants through `i32` duplication. These are not always meaningful C floats before execution; they are deliberate bit-pattern tests.
- NaN handling is a central invariant for compare/min/reciprocal/rsqrt behavior. Output may vary if the guest implementation canonicalizes NaNs differently from expected hardware or if host/compiler math options alter `f2u(NAN)` constants.
- Reciprocal estimate instructions (`vrecpe`, `vrsqrte`) and step instructions (`vrecps`, `vrsqrts`) are approximation-sensitive. Exact expected output belongs to the Valgrind test baseline, not to C-level computations in this source.
- The `VCGE (fp) #0` banner at lines 4635-4645 contains four `vcle.f32 ... #0` tests under a `VCGE` heading after six `vcge.f32 ... #0` tests. This may be intentional coverage of assembler aliases/opposite predicates, but it is visible as a naming mismatch that should be cross-checked before editing.
- Some destination registers overlap source registers, for example `vcgt.f32 d15, d7, d8` receives `d7` as an operand and some tests use high registers such as `d20`, `d21`, `d30`, and `d31`. These combinations test register allocation/encoding coverage and should not be normalized away.
- The final `return 0;` means this is the last chunk of the file; no cleanup or summary code follows.

## Unresolved Cross-Chunk References

- The beginning of `main()` and most earlier instruction groups are outside this chunk, including integer, load/store, and earlier floating-point NEON tests.
- The `VPMIN` section begins before line 4194, so its banner and initial test cases must be read from the prior chunk.
- Macro definitions for `TESTINSN_un`, `TESTINSN_bin`, and helper `f2u()` are earlier in the file and are required to understand the exact inline assembly, output format, clobbers, and two-pass testing pattern.
- The expected-output file or harness that consumes this test output is not visible in this chunk. Semantic pass/fail behavior depends on Valgrind test infrastructure and matching `.stdout.exp`/filter files elsewhere.
- The apparent `VCGE`/`VCLE` zero-comparison overlap should be checked against neighboring chunks or expected output before being classified as a bug.

