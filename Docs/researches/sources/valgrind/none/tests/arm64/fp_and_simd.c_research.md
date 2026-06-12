# Research: sources/valgrind/none/tests/arm64/fp_and_simd.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a74484662755_0001: lines 1-6041
- chunk_f8faef1dbbf4_0002: lines 6042-8221

## Synthesized Findings

### chunk_a74484662755_0001 lines 1-6041

# Chunk Research: chunk_a74484662755_0001

Source: `sources/valgrind/none/tests/arm64/fp_and_simd.c`
Line range: 1-6041

## Scope

This chunk covers the first 6041 lines of Valgrind's AArch64 FP/SIMD test driver. It includes file headers, five hand-written test functions, a large set of macro definitions for scalar FP condition/compare/select tests, almost all macro-generated FP/CONV/INT test declarations, and the first large section of `main()`. The chunk stops inside `main()` at comments for saturating narrowing tests; the corresponding calls and the rest of the driver continue after line 6041.

## APIs And Entry Points

- `test_UMINV`, `test_UMAXV`, `test_SMINV`, and `test_SMAXV` are hand-written across-vector min/max reduction tests. Each emits 10 randomized cases for supported lane shapes: `4s`, `8h`, `4h`, `16b`, and `8b`.
- `test_INS_general` is a hand-written vector lane insertion test from a general register. It covers inserting `x19`/`w19` into `v7.d[0..1]`, `v7.s[0..3]`, `v7.h[0..7]`, and two byte endpoints `v7.b[0]`/`v7.b[15]`.
- `GEN_test_FCCMP_*`, `GEN_test_FCCMPE_*`, `GEN_test_FCMP*`, `GEN_test_FCMEQ*`, `GEN_test_FCMGE*`, `GEN_test_FCMGT*`, `GEN_test_FCMLE*`, `GEN_test_FCMLT*`, `GEN_test_FACGE*`, `GEN_test_FACGT*`, and `GEN_test_FCSEL*` are local preprocessor templates that expand into `static noinline` tests for scalar FP comparisons and conditional select.
- The bulk of lines 1578-4037 instantiates helper macros from `simd.h`, including `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_FOURVEC_TEST`, `GEN_ONEINT_ONEVEC_TEST`, `GEN_UNARY_TEST`, `GEN_BINARY_TEST`, and `GEN_SHIFT_TEST`.
- `main()` begins at line 4048. It asserts `sizeof(V128) == 16`, then calls the generated and hand-written tests in the same FP, CONV, and INT order used by the declaration section.

## Covered Test Families

- FP tests include absolute/negate/sqrt, add/sub/abd/addp, conditional compare and signaling compare, floating comparisons against registers and zero, compare masks, conditional select, div, fused multiply-add/subtract variants, max/min and maxnum/minnum, pairwise and across-vector reductions, MLA/MLS by vector and by element, moves/immediates, multiply and multiply-extended, reciprocal/sqrt estimate and step, and rounding-to-integral forms.
- Conversion tests include scalar and vector FP width conversions, widening/narrowing conversions, FP-to-integer conversions for all AArch64 rounding modes, fixed-point conversions with immediate fractional bit counts, narrowing round-to-odd, integer-to-FP conversions, and integer-register-to-FP forms.
- Integer SIMD tests in this chunk include abs/neg, add/sub and high/narrowing add/sub variants, pairwise and across add, logical/bitwise ops and immediate forms, bit insert/select/eor, count leading sign/zero/popcount, comparisons and zero comparisons, dup/ext/ins/mov between lanes and general registers, multiply/accumulate and long multiply families, min/max pairwise/across variants, saturating abs/neg/add/sub, saturating doubling multiply families, and register-controlled saturating shifts.
- The declaration section also includes table lookup (`tbl`/`tbx`), transpose/zip/unzip permutations, integer reciprocal estimate, and narrow (`xtn`) declarations, though some corresponding `main()` calls may fall after this chunk.

## Control Flow

- Hand-written reduction functions follow a repeated pattern: allocate a small `V128 block`, fill it with `0x55`, randomize inputs with `randV128`, run one inline AArch64 instruction sequence, then print the original input and resulting output using `showV128`.
- `test_INS_general` is straight-line, not loop-driven. Each case resets `block`, populates `block[1].u64[0]` with `randULong`, loads `q7` and `x19`, executes one `ins`, stores `q7` into `block[2]`, and prints before/source/after values.
- Local FP compare macros initialize `block[0..2]` from `randBlock_Doubles` or `randBlock_Floats`, seed `block[3]` with duplicated nibble patterns for NZCV, show the block before, write NZCV with `msr nzcv`, execute one compare/select instruction, read NZCV with `mrs`, store all relevant registers back, and show the block after.
- Macro-generated tests from `simd.h` reset FPSR through `msr fpsr`, load one to four SIMD registers from a `V128` block, execute the requested instruction string, store registers back, read FPSR, mask it with `0xFFFFFF60`, and print before/after state.
- `main()` is a linear test runner. Every call is guarded by `if (1)`, so the guards function as easy compile-time/edit-time toggles rather than runtime branching. Some randomized compare/select tests are wrapped in `DO50(...)` to run 50 cases instead of the default `ITERS` count from `simd.h`.

## State And Data Model

- The test data model is the `V128` union from `simd.h`, viewed as byte, halfword, word, doubleword, half-float, float, or double lanes. The `LaneTy` argument controls how `randV128` populates a vector.
- Most tests use stack-local `V128 block[]` arrays as both input storage and output capture buffers. Inline assembly uses fixed offsets from `&block[0]`, so the array layout is part of each test contract.
- SIMD/vector state is intentionally explicit in the assembly clobber lists. Common clobbers include the selected `vN` registers, scratch vector registers `v16`-`v18`, `x10` for some two-vector tests, `x19` for `test_INS_general`, and `x30` for FPSR handling.
- FP status state is tracked through FPSR for macro-generated instruction tests and through NZCV for compare/conditional-select tests. `showBlock` and `showV128` serialize the raw bit pattern output, not decoded numeric values.
- Random state is external to this chunk. This file consumes `randV128`, `randULong`, `randBlock_Doubles`, and `randBlock_Floats`, but the generator seed and exact distributions are defined elsewhere.

## Dependencies

- Standard C dependencies: `<stdio.h>` for printing, `<assert.h>` for `sizeof(V128)` and macro register assertions, and `<string.h>` for `memset`.
- Local dependency: `simd.h` supplies `V128`, `LaneTy`, scalar typedefs, `ITERS`, `DO50`, all generic test-generation macros, display helpers, random vector/scalar declarations, `randBlock_Doubles`, `randBlock_Floats`, and `dup4x16`.
- The generated inline assembly depends on an AArch64 assembler with FP/AdvSIMD support for the tested instruction mnemonics and lane forms.
- Build/runtime dependency is Valgrind's `none/tests/arm64` test harness and companion implementations for `randUChar`, `randV128`, `randDouble`, `randFloat`, `randBlock_Doubles`, `randBlock_Floats`, and `halfToSingleFPAsInt`.
- Memory instruction tests are explicitly out of this file; the chunk notes that SIMD/FP memory tests live in `none/tests/arm64/memory.c`.

## Risks And Edge Cases

- The file is heavily macro-generated, so a single incorrect macro in `simd.h` affects hundreds of test functions. Conversely, many test declarations here are one-line macro invocations whose real behavior is not visible without expanding `simd.h`.
- Fixed register choices are intentional but fragile. Several tests depend on exact register numbers, scalar/vector aliases, and legal by-element encoding restrictions; comments note that some halfword by-element forms require `Rm <= 15`.
- The hand-written reduction tests store full `q8` after scalar reduction instructions. Correct expectations depend on architectural behavior for the unwritten high bits of the destination SIMD register, so stale register content or zeroing semantics matter.
- Random FP test data intentionally includes normal and special values through helper APIs. This is useful for Valgrind coverage but can make expected output sensitive to NaN payloads, FPSR flags, and target/translator FP edge semantics.
- Some `main()` calls appear to pass lane types that look surprising at a glance, such as `test_fabs_2s_2s(TyDF)` and mixed `TySF`/`TyDF` choices around `faddp`. These may be deliberate randomization choices or legacy mistakes; validating requires checking expected output files and helper behavior.
- Several local macro names and print labels are inconsistent or copy-pasted. For example, some `FCCMPE_S` macros print `"FCCMP_S..."` in the before label while the generated function/test name says `FCCMPE_S`.
- There are visible duplicate-looking by-element tests where the test name says `_h4` but the instruction string uses `v3.h[1]` for several `smlal2`/`umlal2`/`smlsl2`/`umlsl2`/`smull2`/`umull2` cases. This may be intentional aliasing coverage or a test defect.
- The chunk boundary cuts through `main()` before the driver returns, so this slice alone is not compilable as a complete C translation unit if extracted independently.

## Unresolved Cross-Chunk References

- Lines after 6041 contain the actual calls for `sqrshrn`, `uqrshrn`, `sqshrn`, `uqshrn`, `sqrshrun`, and `sqshrun` tests introduced by comments at the chunk boundary.
- The remainder of `main()` after line 6041 likely invokes additional declarations already present in this chunk, including later saturating shift/narrow, table/permutation, reciprocal estimate, zip/unzip, `xtn`, and final program return logic.
- Implementations of all generic macros and random/display helpers live in `simd.h` and companion source files; this chunk only shows their use.
- Expected-output files and test harness metadata determine whether the visible oddities are accepted historical behavior or bugs, but those files are outside the requested line range.


### chunk_f8faef1dbbf4_0002 lines 6042-8221

# Chunk Research: chunk_f8faef1dbbf4_0002

Source path: `sources/valgrind/none/tests/arm64/fp_and_simd.c`  
Line range: 6042-8221

## Scope

This chunk covers the final portion of `main()` for the AArch64 FP/SIMD instruction test executable, followed by two large comment-only instruction inventories. The executable code runs from lines 6042-6881; lines 6884-8221 are documentation comments that list covered instructions alphabetically and by lane/configuration grouping.

The line range begins inside an existing `main(void)` body, so initialization and earlier FP/integer test calls are outside this chunk.

## APIs And Entry Points

- `main(void)` continues from an earlier chunk and returns `0` at line 6880.
- The chunk invokes many generated `static void test_* (LaneTy ty)` helpers. They are not defined in this range; they are generated earlier in the file through macros from `simd.h`, especially `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_UNARY_TEST`, and `GEN_SHIFT_TEST`.
- The visible argument API is the `LaneTy` enum from `simd.h`: `TyD`, `TyS`, `TyH`, and `TyB` select the random input lane width for each generated test.
- The tests named in this chunk correspond to concrete AArch64 scalar/vector SIMD instructions, for example `test_sqrshrn_s_d_1(TyD)`, `test_sqshl_2d_2d_63(TyD)`, `test_tbl_16b_4reg(TyB)`, and `test_zip2_8b_8b_8b(TyB)`.
- No new functions, structs, typedefs, macros, or exported symbols are declared in this chunk.

## Executable Control Flow

The executable portion is a straight-line test driver. Every call is guarded by `if (1)`, so all listed tests are always executed unless a developer manually changes a guard.

Major call groups:

- Lines 6042-6095: scalar saturating narrowing and signed-to-unsigned narrowing shifts: `sqrshrn`, `uqrshrn`, `sqshrn`, `uqshrn`, `sqrshrun`, and `sqshrun`, with representative immediates for D-to-S, S-to-H, and H-to-B forms.
- Lines 6097-6210: vector `{2}` and non-`{2}` forms of the same narrowing families, covering 2D-to-2S/4S, 4S-to-4H/8H, and 8H-to-8B/16B cases.
- Lines 6212-6326: immediate saturating shift-left families `sqshl`, `uqshl`, and `sqshlu`, first scalar and then vector, with boundary or near-boundary immediates such as 0, 32, 63 for D lanes and 0, 7 for B lanes.
- Lines 6328-6361: saturating narrowing conversion families `sqxtn`, `uqxtn`, and `sqxtun`, scalar and vector `{2}` variants.
- Lines 6363-6376: signed/unsigned rounded halving add, `srhadd` and `urhadd`, over S/H/B vector lane shapes.
- Lines 6378-6398: register-controlled signed/unsigned shifts, `sshl` and `ushl`, scalar D and vector lane forms.
- Lines 6400-6472: immediate plain left/right shifts, `shl`, `sshr`, and `ushr`, scalar and vector forms.
- Lines 6474-6526: shift-right-and-accumulate, `ssra` and `usra`, scalar and vector forms.
- Lines 6528-6602: rounded register/immediate shift-right forms, `srshl`, `urshl`, `srshr`, and `urshr`.
- Lines 6604-6656: rounded shift-right-and-accumulate, `srsra` and `ursra`.
- Lines 6658-6695: widening shift-left-long forms, `sshll`, `sshll2`, `ushll`, and `ushll2`.
- Lines 6697-6723: signed/unsigned saturating add with mixed signedness, `suqadd` and `usqadd`, scalar and vector forms.
- Lines 6725-6749: table lookup and extension, `tbl` and `tbx`, with one to four table registers for 8B and 16B forms.
- Lines 6751-6766: transpose instructions `trn1` and `trn2`.
- Lines 6768-6773: unsigned reciprocal estimate helpers `urecpe` and `ursqrte`.
- Lines 6775-6806: unpack/zip permutation instructions `uzp1`, `uzp2`, `zip1`, and `zip2`.
- Lines 6808-6814: plain narrowing `xtn` and `xtn2`.
- Lines 6816-6878: memory instruction families are listed as comments only; actual SIMD/FP memory tests are explicitly delegated to `none/tests/arm64/memory.c`.
- Lines 6880-6881: `main()` returns success and closes.

There are no loops, branches based on runtime state, error exits, or local variables visible in this chunk. Looping occurs inside the generated test helpers.

## State And Data Flow

The chunk itself maintains no local state beyond continuing `main()`'s call sequence. State is created inside each generated helper:

- Helpers allocate local `V128 block[]` arrays.
- Helpers initialize blocks with `memset(..., 0x55, ...)`, randomize inputs with `randV128`, execute inline AArch64 assembly, store the destination vector/register state back into the block, read `fpsr`, and print hex-formatted input/result state with `showV128`.
- `LaneTy` arguments control how `randV128` fills data. For example, D-lane tests pass `TyD`, S-lane tests pass `TyS`, H-lane tests pass `TyH`, and B-lane tests pass `TyB`.
- FPSR is not directly referenced by this chunk, but the generated macros reset and capture it around instruction execution. Saturating integer SIMD instructions may also affect FPSR/QC-related state depending on the instruction and macro behavior.

The comment blocks from lines 6884-8221 have no runtime state. They duplicate the instruction coverage in two forms:

- Lines 6884-7583: alphabetical instruction inventory.
- Lines 7586-8221: grouped inventory split into `FP`, `CONV`, `INT`, and `MEM` sections.

## Dependencies

- `simd.h` provides `LaneTy`, `V128`, `ITERS`, `randV128`, `randULong`, `showV128`, and the macro generators that define the `test_*` functions called here.
- Standard headers used by the file, visible from earlier context, include `stdio.h`, `assert.h`, and `string.h`.
- The C compiler and assembler must accept AArch64 NEON/FP inline assembly mnemonics used by the generated helpers.
- The runtime environment must be AArch64-capable or a compatible Valgrind/VEX test environment that can execute these instructions.
- The correctness oracle is textual output: each helper prints the instruction mnemonic, input bytes, output bytes, and FPSR mask. Valgrind tests generally compare this against expected `.stdout.exp` files outside this chunk.
- Memory instruction test coverage is explicitly external: this file does not execute the memory tests listed at lines 6816-6878 and 8160-8221; those live in `none/tests/arm64/memory.c`.

## Risks And Fragility

- The executable section is extremely repetitive. It is easy for a single missing call, wrong lane type, wrong immediate, or mismatched test name to leave an instruction encoding untested while the comments still claim coverage.
- Because every call is guarded by `if (1)`, the guards provide manual disable points but no real runtime selection. Any accidental change to `if (0)` would silently remove coverage.
- The chunk starts mid-`main`, so this research cannot confirm whether earlier setup, seeding, output normalization, or preceding test ordering imposes assumptions on these calls.
- Generated helper behavior is outside the chunk. A bug in `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_UNARY_TEST`, or `GEN_SHIFT_TEST` would affect large portions of this call list uniformly.
- Some instruction descriptions in the comment inventories appear typo-prone, for example `addv ... 18b` where `8b` may have been intended. Since the comments are not executable, such typos can mislead future coverage audits without failing the test.
- Test output order is part of the observable contract. Reordering calls or adding/removing lines can break expected-output comparisons even if the assembly behavior remains correct.
- The table lookup/extension tests use generated helper bodies with multiple vector registers and scratch register assumptions from earlier definitions. The visible call list alone cannot prove all clobbers are complete.

## Unresolved Cross-Chunk References

- The beginning of `main()` and all earlier call groups are outside this range. Whole-file research must merge this chunk with prior chunks to describe complete program ordering.
- Definitions of the called `test_*` helpers are outside this range, mostly generated before `main()` by macro invocations. This chunk only observes call sites.
- `simd.h` macro implementations and helper functions such as `randV128`, `randUChar`, `halfToSingleFPAsInt`, and `showV128` are external to this source chunk.
- Expected-output files, build rules, and Valgrind test harness integration are outside this chunk.
- The memory test handoff references `none/tests/arm64/memory.c`; the actual `ld*`/`st*` SIMD/FP memory coverage is not visible here.

