# Research: sources/valgrind/none/tests/arm64/integer.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5980c973d0b7_0001: lines 1-2802
- chunk_6f6d25e6c430_0002: lines 2803-5342
- chunk_b1fccfe41c28_0003: lines 5343-7880
- chunk_35fc89d66c60_0004: lines 7881-10782

## Synthesized Findings

### chunk_5980c973d0b7_0001 lines 1-2802

# Chunk Research: chunk_5980c973d0b7_0001

Source path: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 1-2802

## Scope

This chunk is the opening slice of Valgrind's AArch64 integer instruction test source. It defines the local C types, inline-assembly test macros, constant bit patterns, and starts the large `test_arith(void)` routine. The requested range covers initial ad-hoc arithmetic tests, immediate arithmetic/logical/move-wide instruction tests, and the beginning of the optional generated `TEST_BFM` bitfield-move matrix.

The range is not a complete C translation unit and not even a complete function. `test_arith` starts at line 151 and remains open past line 2802; the `#if TEST_BFM` block starts at line 541 and also remains open past this chunk. The chunk ends mid-sequence while testing 64-bit `ubfm`, `sbfm`, and `bfm` with `immr=42, imms=3`.

## APIs And Data Defined

- `TEST_BFM` is a compile-time switch. If not supplied by the build, this file defaults it to `1`, enabling the very large bitfield-move test block.
- Includes standard C headers: `stdio.h` for output, `malloc.h` for `memalign` used later in the file, `string.h` for `memset` used later, and `assert.h` for assertions used later.
- Defines local scalar aliases: `UChar`, `UShort`, `UInt`, `Int`, `Long`, `ULong`, and `Bool`, plus `False`/`True`. `UChar` is redundantly typedefed twice in this chunk.
- Defines four inline-assembly harness macros:
  - `TESTINST1(instruction, RD, carryin)` runs an instruction with only an output register of interest.
  - `TESTINST2(instruction, RNval, RD, RN, carryin)` seeds one input register and records one output.
  - `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` seeds two input registers and records one output.
  - `TESTINST4(instruction, RMval, RNval, RAval, RD, RM, RN, RA, carryin)` seeds three input registers and records one output; it is defined here for later multiply/accumulate-style tests but has no visible test invocation in this chunk.
- Defines constant operand patterns `ALL5s`, `ALLas`, and `ALLfs`.
- Defines `static __attribute__((noinline)) void test_arith(void)`, whose visible body emits text sections and many `TESTINST*` calls.

Visible instruction coverage includes:

- Register arithmetic and flag variants: `add`, `adc`, `adcs`, `sbc`, `sbcs` for both `x` and `w` operand widths.
- Comparisons and condition-code reads: `cmp ... ; cset`, and `cmp ... ; mrs x3, nzcv` for 64-bit and 32-bit comparisons.
- Immediate arithmetic: `add`, `adds`, `sub`, `subs` with 12-bit immediates and `lsl #0`/`lsl #12` forms.
- Logical immediates: `and`, `ands`, `orr`, and `eor` with selected 64-bit and 32-bit bitmask immediates.
- Move-wide instructions: `movz`, `movn`, and a compound `movn` plus multiple `movk` sequence.
- Optional 64-bit bitfield moves under `TEST_BFM`: `ubfm`, `sbfm`, and `bfm` prefixed by `mov x3, x5` so `bfm` can be tested as a destination-preserving insert operation.

## Control Flow

The visible runtime control flow is straight-line test execution inside `test_arith`. There are no loops, branches, helper calls, or data-dependent decisions in this chunk beyond the C preprocessor gate around `TEST_BFM`.

Each `TESTINST*` macro expands to a scoped block that:

1. Creates local `ULong` temporaries for the result, output NZCV value, and input NZCV value.
2. Initializes the architectural carry flag by writing `nzcv` with `msr nzcv,%N`, using bit 29 when `carryin` is true.
3. Moves C operand values into fixed AArch64 registers named by macro arguments.
4. Executes the literal assembly instruction string supplied by the test case.
5. Copies the chosen architectural output register into a compiler-allocated C output register.
6. Reads the post-instruction NZCV state with `mrs`.
7. Prints a deterministic line containing the instruction text, register outputs, input operands, carry-in, the high NZCV bits, and decoded `N`, `Z`, `C`, `V` letters.

The `#if TEST_BFM` block is compile-time control flow. When disabled, the massive generated bitfield tests beginning at line 541 are omitted, making compile/run time smaller. When enabled, execution continues through the visible generated matrix and into later chunks.

## State And Data Effects

- The test mutates real AArch64 architectural state inside inline assembly: general-purpose registers named in macro arguments and the NZCV condition flags.
- The macros declare register clobbers for the named AArch64 registers, `cc`, and `memory`, preventing the compiler from assuming those values or condition codes survive the assembly block.
- Output is written to standard output with `printf`. The file appears to be an oracle-producing test: correctness is judged by comparing printed instruction results and flags against expected output elsewhere in the Valgrind test suite.
- No heap, global, or persistent C data is modified in this chunk. Local variables exist only inside macro expansion blocks.
- `TESTINST3` for `bfm` first runs `mov x3, x5`; this intentionally makes the old destination value part of the tested state, unlike `ubfm`/`sbfm` which overwrite by definition.
- 32-bit `w` instruction forms are tested while the harness prints the 64-bit `x3` register. This captures AArch64's architectural zero-extension behavior for writes to `w` registers.
- NZCV input carry matters for `adc`/`adcs`/`sbc`/`sbcs`; most other visible tests pass carry-in `0` but still print the resulting NZCV state.

## Dependencies

- Requires an AArch64 assembler/compiler that accepts the inline assembly syntax and system-register operations `msr nzcv` and `mrs nzcv`.
- Depends on GNU C extensions: `__attribute__((noinline))`, GNU-style `__asm__ __volatile__`, named clobber strings formed from macro parameters, and `unsigned long long` formatting with `%llx`.
- Depends on the C library for `printf`; included `malloc.h`, `string.h`, and `assert.h` are present for later file regions outside this chunk.
- Depends on the Valgrind test harness outside this source file for compilation flags, architecture selection, expected-output comparison, and likely a `.vgtest`/`.stderr.exp` or `.stdout.exp` companion.
- The macro output format is an implicit API to expected-result files. Changing spacing, register labels, operand ordering, or flag formatting would affect test comparisons even if instruction behavior is unchanged.
- Later chunks provide the end of the `TEST_BFM` block, the end of `test_arith`, additional instruction-family tests, and `main`, which eventually calls `test_arith`.

## Risks And Invariants

- The inline assembly strings are intentionally literal AArch64 instruction cases. Refactoring them into computed strings or changing register names would change what the assembler emits and may invalidate the test.
- `msr nzcv`/`mrs nzcv` may not be accepted or executable in every AArch64 environment. The test assumes user-mode access to NZCV as supported by the target toolchain/runtime.
- The macros rely on clobbering exactly the fixed architectural registers passed as macro arguments. Incorrect clobbers could let the compiler allocate an input/output temporary in a register overwritten by the inline assembly.
- Result printing uses `ULong` and `%016llx`; this assumes `ULong` matches `unsigned long long int` and that the host C ABI formats it as expected.
- The generated `TEST_BFM` section is huge and explicitly documented as slow to compile and run. The default `TEST_BFM=1` gives maximum coverage but can be expensive in automated research or CI contexts.
- The visible `SUB imm12` heading repeats `sub w3` groups where a reader might expect both `x` and `w` non-flag forms. This may be intentional generated/ad-hoc coverage, but whole-file context is needed before treating it as a defect.
- `ADR/ADRP` is marked missing because results are PC-dependent. Re-enabling such tests would require expected-output handling that tolerates address variance.
- The chunk boundary is inside both a preprocessor block and a C function. Syntax-only validation of this requested range as a standalone fragment will fail.
- The final visible `TESTINST3` sequence is incomplete as a logical group; line 2803 continues more `ubfm x3, x4, #42, #3` coverage.

## Unresolved Cross-Chunk References

- `#if TEST_BFM` opened at line 541 is closed later at line 8505, outside this chunk. The complete 64-bit bitfield matrix and any subsequent 32-bit bitfield tests must be reconciled with later chunks.
- `test_arith` closes later at line 10768, outside this chunk. The visible function body cannot be considered complete here.
- `main` is outside this range and later calls `test_arith`; this chunk alone does not show program entry or test ordering relative to any other functions.
- `TESTINST4` is defined here but its actual users are outside this chunk.
- The included `malloc.h`, `string.h`, and `assert.h` dependencies are unused in this range but are likely consumed by later memory/load-store or assertion-based tests.
- Expected output files and Valgrind test metadata are outside the chunk, so the exact oracle for these printed results is not visible here.
- The generated origin of the `TEST_BFM` operand matrix is not visible; the chunk shows fixed test vectors but not how they were produced or selected.


### chunk_6f6d25e6c430_0002 lines 2803-5342

# Chunk Research: chunk_6f6d25e6c430_0002

Source path: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 2803-5342

## Scope

This chunk is a middle slice of the large AArch64 integer-instruction regression test function `test_arith()`. It is entirely inside the `#if TEST_BFM` region that emits the huge bitfield-move test matrix. The range starts mid-way through the 64-bit `ubfm`/`sbfm`/`bfm` sweep at `mov x3, x5 ; ubfm x3, x4, #42, #3` and ends mid-way through the 32-bit sweep at `mov x3, x5 ; ubfm w3, w4, #1, #10`.

The chunk contains generated-style `TESTINST3(...)` invocations only. It has no function declarations, local variable declarations outside macro expansion, loops, branches, preprocessor directives, or closing braces. The visible lines are test data plus inline-assembly instruction strings consumed by the macro definitions near the top of the file.

## APIs And Test Surface

- The only invoked API is the file-local `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` macro.
- There are 2,533 visible `TESTINST3` invocations in this requested line range. The source range contains 2,540 physical lines, with the difference coming from blank or non-matching lines in the exact extraction/counting method.
- Every invocation passes `RD=x3`, `RM=x4`, `RN=x5`, and `carryin=0`.
- Every instruction string has the shape `mov x3, x5 ; <bfm-op> <dest>, <src>, #immr, #imms`. The leading `mov x3, x5` seeds the destination register before running the bitfield instruction, which matters for `bfm` because it merges into the original destination value.
- The operation coverage in this chunk is balanced across the three bitfield families: 845 `ubfm` cases, 844 `sbfm` cases, and 844 `bfm` cases.
- The first part tests 64-bit destinations and sources: `ubfm x3, x4`, `sbfm x3, x4`, and `bfm x3, x4`.
- The final part tests 32-bit destinations and sources: `ubfm w3, w4`, `sbfm w3, w4`, and `bfm w3, w4`.
- For each visible immediate pair, the generator usually emits 30 lines: 10 input pairs multiplied by the three instruction variants. Two boundary pairs are partial because this chunk starts and ends in the middle of larger generated groups: `#42, #3` has 24 visible lines and `#1, #10` has 19 visible lines.

Visible immediate-pair coverage:

- 64-bit `x3, x4`: starts with the tail of `#42, #3`, then covers `#42` with `#16`, `#29`, `#42`, `#55`, `#60`, `#61`, `#62`, `#63`; covers `#55`, `#60`, `#61`, `#62`, and `#63` against the visible second-immediate set `#0`, `#1`, `#2`, `#3`, `#16`, `#29`, `#42`, `#55`, `#60`, `#61`, `#62`, `#63`.
- 32-bit `w3, w4`: covers `#0` with `#0`, `#1`, `#2`, `#3`, `#10`, `#17`, `#24`, `#28`, `#29`, `#30`, `#31`; then covers `#1` with `#0`, `#1`, `#2`, `#3`, and the visible beginning of `#10`.

## Control Flow

There is no explicit C control flow in this chunk. Runtime control is linear through macro-expanded statements when `test_arith()` executes and `TEST_BFM` is nonzero.

For each `TESTINST3` expansion, the generated runtime sequence is:

1. Build `nzcv_in` from `carryin`, which is always zero in this chunk.
2. Use inline assembly to write NZCV with `msr nzcv,%4`.
3. Move `RMval` into the named `RM` register, here `x4`.
4. Move `RNval` into the named `RN` register, here `x5`.
5. Execute the instruction string, which first copies `x5` into `x3` and then performs the selected `ubfm`, `sbfm`, or `bfm` operation using `x4`/`w4`.
6. Copy destination register `x3` back to the C output variable.
7. Read NZCV back with `mrs`.
8. Print a formatted one-line result containing the instruction text, output register value, input operands, carry-in, and NZCV flags.

Because the chunk is in the `#if TEST_BFM` block, compiling with `-DTEST_BFM=0` removes all of these tests.

## State And Data Effects

- The visible C text itself declares no persistent state. All state effects come from the `TESTINST3` macro's local variables and inline assembly.
- Each test mutates architectural registers `x3`, `x4`, and `x5` in the inline assembly block and declares those clobbers to the compiler through macro arguments.
- Each test writes and reads NZCV. The bitfield instructions under test are expected not to alter condition flags, so the printed NZCV value helps catch translator/emulator flag side effects.
- Each test writes to stdout via `printf` in the macro expansion.
- The input values are hard-coded 64-bit constants. For the 32-bit `w3`/`w4` instructions, the architecture-level operation observes the low 32 bits of `x4` and writes a zero-extended result into `x3`.
- `bfm` behavior depends on the preloaded destination value from `x5`; `ubfm` and `sbfm` do not use the old destination value in the same way, but they still share the same macro input/print format.

## Dependencies

- Depends on the macro definitions near the top of `integer.c`, especially `TESTINST3`, the `ULong` typedef, and the `printf` formatting used by all instruction tests.
- Depends on `test_arith()` surrounding this range. This chunk is not syntactically standalone; the enclosing function starts at line 151, the `#if TEST_BFM` block starts at line 541, and the closing `#endif` appears later at line 8505.
- Depends on an AArch64 compiler/assembler accepting the embedded instruction strings and system-register operations `msr nzcv` and `mrs nzcv`.
- Depends on Valgrind or native AArch64 execution semantics for `ubfm`, `sbfm`, and `bfm`, including wraparound immediate behavior, signed-vs-unsigned extension, destination merging, 32-bit zero-extension, and NZCV preservation.
- Depends on stdout comparison infrastructure outside this chunk: these calls print observed behavior; expected output and test harness interpretation are not in this range.
- Compile-time dependency on `TEST_BFM`; the file comments note that this block is very large and can be disabled because it takes substantial compile/run time.

## Risks And Invariants

- The range starts and ends mid-generated group. A chunk-local reader must not infer that the first and last immediate pairs are complete.
- The instruction strings include leading spaces before `bfm` in `" ;  bfm ..."` for alignment with the other mnemonics. This is harmless for assembly, but expected-output matching includes the instruction string printed by `printf`, so whitespace changes can affect test baselines.
- The macro uses fixed register names passed as macro tokens and also lists them as clobbers. Changing register choices or using registers that conflict with compiler allocation constraints could make the inline assembly invalid or miscompile.
- The `mov x3, x5` prefix is part of the semantics under test for `bfm`; removing it would change destination-merge coverage.
- All visible carry inputs are zero. Any claim about carry-in variation for these bitfield tests must be validated against other chunks, not this one.
- The chunk stresses edge immediate values near the 64-bit boundary (`#60` through `#63`) and the 32-bit boundary (`#28` through `#31`). These are high-risk cases for decoder/IR lowering off-by-one errors, wraparound extraction, sign extension, and zero extension.
- Because this is generated data, individual hex constants are not self-documenting. Manual edits to one operand can silently alter expected coverage without changing compile-time structure.
- `TEST_BFM=1` greatly increases compile and runtime size. Tooling that parses or transforms this file must tolerate thousands of repeated macro calls without assuming handwritten structure.

## Unresolved Cross-Chunk References

- Lines before 2803 contain the start of `test_arith()`, the macro definitions, and the beginning of the `TEST_BFM` matrix, including earlier 64-bit immediate pairs such as the head of `#42, #3`.
- Lines after 5342 contain the remainder of the 32-bit BFM matrix, including the rest of `#1, #10`, later `immr`/`imms` combinations through `#31`, the `#endif /* if TEST_BFM */`, and subsequent non-BFM integer tests.
- Expected-output files or harness definitions that consume the printed lines are outside this chunk.
- The generator or script that produced this exhaustive-looking table is not visible here, so the rationale for exactly 10 operand pairs per immediate combination must be inferred from pattern rather than proven from this chunk alone.


### chunk_b1fccfe41c28_0003 lines 5343-7880

# Chunk Research: chunk_b1fccfe41c28_0003

Source: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 5343-7880

## Scope

This chunk is a contiguous slice of the large `TEST_BFM` block inside `test_arith`. It contains generated-style AArch64 bitfield move test cases for 32-bit `w` registers only. The chunk starts mid-way through the `immr=1, imms=10` group and ends mid-way through the `immr=30, imms=1` group, so both boundaries depend on neighboring chunks for complete coverage.

The chunk contains 2,538 `TESTINST3` macro invocations:

- `ubfm w3, w4, #immr, #imms`: 846 cases.
- `sbfm w3, w4, #immr, #imms`: 846 cases.
- `bfm w3, w4, #immr, #imms`: 846 cases.

Each instruction string is prefixed with `mov x3, x5 ;`, so every case first seeds destination register `x3` from `x5`, then executes the selected 32-bit bitfield instruction using `w4` as the source and `w3` as the architectural destination.

## APIs And Harness Use

The only API used directly in this chunk is the file-local macro `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)`, defined earlier in the file. The chunk consistently passes:

- `instruction`: an inline assembly string such as `mov x3, x5 ; sbfm w3, w4, #1, #10`.
- `RMval`: a 64-bit hex literal loaded into `x4`, which supplies the low 32-bit input seen by `w4`.
- `RNval`: a 64-bit hex literal loaded into `x5`, used to seed `x3` before `bfm` and to exercise zero-extension/overwrite behavior for all three instructions.
- `RD`, `RM`, `RN`: always `x3`, `x4`, `x5`.
- `carryin`: always `0`.

Macro expansion writes `NZCV` from `carryin`, moves `RMval` into `x4`, moves `RNval` into `x5`, runs the instruction string, copies `x3` to an output C variable, reads `NZCV`, and prints the instruction, inputs, output, carry-in, and flags. This chunk provides test vectors, not C helper functions or reusable exported APIs.

## Control Flow

There is no explicit C control flow in this line range. Execution is straight-line through the macro-expanded inline assembly statements in source order.

At file scope, this chunk is controlled by surrounding context:

- It is inside `static __attribute__((noinline)) void test_arith(void)`.
- It is inside `#if TEST_BFM`, which defaults to enabled unless the build defines `TEST_BFM=0`.
- `main` calls `test_arith()` unconditionally through `if (1) test_arith();`.

Within each macro invocation, the instruction sequence is deterministic:

1. Set `NZCV` according to `carryin` (`0` throughout this chunk).
2. Load `x4` and `x5` with the two test literals.
3. Execute `mov x3, x5`.
4. Execute one of `ubfm`, `sbfm`, or `bfm` against `w3`/`w4`.
5. Capture `x3` and `NZCV` for printed output.

## State

The relevant machine state per case is:

- `x4`/`w4`: source operand for the bitfield instruction. Although a 64-bit literal is loaded into `x4`, the instruction reads `w4`, so only bits 31:0 participate in the tested operation.
- `x5`: destination seed copied into `x3` before the bitfield instruction. This matters most for `bfm`, which merges selected bits into an existing destination. For `ubfm` and `sbfm`, it still verifies that 32-bit destinations write/zero-extend as expected.
- `x3`/`w3`: destination and captured output. Because the instruction destination is `w3`, AArch64 zero-extension of writes to 32-bit registers is part of the observable result in `x3`.
- `NZCV`: initialized to no carry and then captured. Bitfield move instructions normally do not update flags, so the output confirms flag preservation across these cases.

The immediate coverage visible in this chunk includes `immr` values `1, 2, 3, 10, 17, 24, 28, 29, 30` and `imms` values `0, 1, 2, 3, 10, 17, 24, 28, 29, 30, 31`. It covers 86 distinct `(immr, imms)` pairs. Most complete pairs have 30 lines, meaning 10 triplets of `ubfm`, `sbfm`, and `bfm`; boundary pairs are partial because the chunk starts and ends in the middle of larger generated groups.

## Dependencies

This chunk depends on earlier definitions in the same file:

- Type aliases such as `ULong`.
- The `TESTINST3` macro and its inline assembly/printf formatting.
- The `TEST_BFM` preprocessor switch.
- Standard headers included earlier, especially `stdio.h` for `printf`.

It also depends on the target assembler/compiler accepting AArch64 inline assembly and the named architectural registers in clobber lists. The test is intended for AArch64 builds, as noted by the file's compile comment.

## Risks

- The chunk is generated and very large; manual edits are risky because a single literal, register name, immediate, or macro argument ordering change can silently alter one test vector.
- The line range starts at `sbfm w3, w4, #1, #10` after earlier `ubfm` cases for the same immediate pair, and ends at `ubfm w3, w4, #30, #1` before the corresponding following `sbfm`/`bfm` cases. Any per-chunk interpretation must account for these split groups.
- All cases use `carryin=0`. This is fine for bitfield operations that do not consume carry, but flag-preservation behavior with initial carry set is not exercised here.
- The use of 64-bit random-looking literals with 32-bit `w` instructions intentionally tests low-word behavior and zero-extension. A reader could misinterpret high literal bits as source bits for the operation; they are only relevant when loaded or when the final `x3` value is inspected after zero-extension.
- The entire block may be excluded at compile time with `-DTEST_BFM=0`, so tests in this chunk are conditional despite being in the normal source path by default.

## Unresolved Cross-Chunk References

- The start of the 32-bit BFM section, including its `printf("UBFM(32)")`, `printf("SBFM(32)")`, and `printf("BFM(32)")` headers, appears before this chunk.
- The `immr=1, imms=10` group begins before line 5343; this chunk starts after earlier cases in that group.
- The `immr=30, imms=1` group continues after line 7880, and subsequent groups for `immr=30` and `immr=31` are outside this chunk.
- The enclosing `#endif /* if TEST_BFM */` appears later, after the full 32-bit bitfield suite.
- The actual semantics of `TESTINST3`, including `NZCV` handling, clobbers, output formatting, and register setup, are defined earlier and must be considered when merging this chunk with neighboring reports.


### chunk_35fc89d66c60_0004 lines 7881-10782

# Chunk Research: chunk_35fc89d66c60_0004

Source: `sources/valgrind/none/tests/arm64/integer.c`
Line range: 7881-10782

## Scope

This chunk is the final part of the oversized ARM64 integer instruction test source. It begins inside the large `TEST_BFM`-guarded 32-bit bitfield-move test block, continues through later instruction families in `test_arith()`, closes `test_arith()`, and defines `main()`.

The code is mostly macro-driven inline assembly test cases. Each test emits a formatted line containing the instruction string, destination value, input operands, carry input, and resulting NZCV flags.

## APIs and Entry Points

- `test_arith()` is not declared in this chunk, but lines 7881-10768 are part of its body. It is a `static __attribute__((noinline)) void` function defined earlier in the file.
- `main(void)` is defined at lines 10778-10782. It calls `test_arith()` unconditionally via `if (1) test_arith();` and returns `0`.
- The chunk uses file-level test macros defined before the chunk:
  - `TESTINST2(instruction, RNval, RD, RN, carryin)`
  - `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)`
  - `TESTINST4(instruction, RMval, RNval, RAval, RD, RM, RN, RA, carryin)`
- The chunk defines helper constants and helper macros locally:
  - Lines 9338-9347 define `NN0` through `NN9` for extended-register add/sub test operands.
  - Lines 9747-9755 define `PRE`, `POST`, `TEST_CCMP_X_imm`, and `TEST_CCMN_X_imm`.
  - Lines 9897-9905 define `PRE`, `POST`, `TEST_CCMP_W_imm`, and `TEST_CCMN_W_imm`.
  - Lines 10067-10075 define `PRE`, `POST`, `TEST_CCMP_X_reg`, and `TEST_CCMN_X_reg`.
  - Lines 10217-10225 define `PRE`, `POST`, `TEST_CCMP_W_reg`, and `TEST_CCMN_W_reg`.

## Instruction Coverage

- Lines 7881-8506: tail of the `TEST_BFM` block for 32-bit `ubfm`, `sbfm`, and `bfm`. The chunk starts mid-sequence, around `w3,w4,#30,#1`, and continues through high immediate combinations including `#31,#31`. Each test first copies `x5` to `x3`, then executes the 32-bit bitfield operation into `w3`; this preserves a visible prior destination for `bfm` merge semantics while also exposing 32-bit destination zeroing behavior.
- Lines 8508-8575: `EXTR(64)` test cases. These use `extr x3, x4, x5, #imm` with representative 64-bit source pairs and immediate shifts from low values through boundary values such as `#63`.
- Lines 8577-8644: `EXTR(32)` test cases. These mirror the extract coverage for `w3,w4,w5`, including 32-bit boundary immediates.
- Lines 8646-8715: 64-bit register add/sub family: `add`, `adds`, `sub`, and `subs` with plain, `lsl`, `lsr`, and `asr` shifted-register forms.
- Lines 8717-8786: 32-bit register add/sub family with the same shifted-register coverage using `w21,w22,w23`.
- Lines 8788-8958: 64-bit logical register operations: `and`, `orr`, `eor`, `ands`, and bic/orn/eon/bics-style variants with shifted register forms.
- Lines 8960-9130: 32-bit logical register operations with comparable coverage.
- Lines 9132-9142: `umulh` and `smulh` high-half multiplication on 64-bit operands.
- Lines 9144-9190: `madd` and `msub` for both `x` and `w` forms, using `TESTINST4` to include the accumulate/subtract operand.
- Lines 9192-9334: conditional select family for 64-bit and 32-bit operands: `csel`, `csinc`, `csinv`, and `csneg` after `cmp`, across conditions including `eq`, `ne`, `cc`, `cs`, `mi`, `pl`, `vc`, and `vs`.
- Lines 9336-9743: extended-register add/sub tests. The 64-bit block uses `add/adds/sub/subs x21,x22,{w23|x23},<extend> #0..#4` across `uxtb`, `uxth`, `uxtw`, `uxtx`, `sxtb`, `sxth`, `sxtw`, and `sxtx`. The 32-bit block then exercises `w21,w22,w23` forms with supported extends and shifts.
- Lines 9745-10063: conditional compare and conditional compare negative with immediate operand forms, first 64-bit then 32-bit. The tests write an initial NZCV pattern, execute `ccmp` or `ccmn`, then read back NZCV into `x23`.
- Lines 10065-10383: conditional compare and conditional compare negative with register operand forms, first 64-bit then 32-bit. These reuse the same NZCV setup/readback strategy as the immediate form.
- Lines 10385-10427: byte/bit reversal operations: `rev`, `rbit`, `rev16`, and `rev32`, covering 64-bit and relevant 32-bit forms.
- Lines 10429-10439: `clz` for `x` and `w` operands with all-ones, zero, and mixed values.
- Lines 10441-10526: `cls` for `x` and `w` operands, including sign-boundary patterns, all-ones, all-zero, low-nibble values, and mixed values.
- Lines 10530-10612: variable shifts and rotates: `lslv`, `lsrv`, `asrv`, and `rorv` for 64-bit and 32-bit operands. The `rorv` cases explicitly probe rotation counts around modulo boundaries: `0`, `1`, `2`, `61`-`65` for 64-bit and `0`, `1`, `2`, `29`-`33` for 32-bit.
- Lines 10614-10728: signed and unsigned divide for 64-bit and 32-bit forms. Tests include random large values, positive/negative division around non-even quotients, division by zero, zero divided by zero, negative divided by zero, and signed overflow edge cases such as minimum integer divided by `-1`.
- Lines 10730-10766: long multiply-add/subtract operations: `umaddl`, `smaddl`, `umsubl`, and `smsubl`, each using two 32-bit inputs and a 64-bit accumulator into an `x` destination.

## Control Flow

The control flow is straight-line inside `test_arith()`. Instruction-family headings are printed with `printf`, then a series of macro invocations expands to inline assembly and output formatting. There are no loops or runtime branches in the chunk except:

- The preprocessor-controlled tail of `#if TEST_BFM`, which was opened before this chunk and closed inside it near the transition to `EXTR`.
- The trivial `if (1)` in `main()`, which always calls `test_arith()`.

The CCMP/CCMN helper macros embed multiple instructions in a single test string:

1. `msr nzcv,x24` initializes NZCV from the macro-provided value.
2. `ccmp` or `ccmn` executes conditionally.
3. `mrs x23,nzcv` captures the final flags as the tested destination.

## State and Data Flow

- General-purpose register state is set by the test macros before each instruction:
  - `TESTINST2` initializes one input register and reads one destination.
  - `TESTINST3` initializes two input registers and reads one destination.
  - `TESTINST4` initializes three input registers and reads one destination.
- NZCV state is explicitly initialized by each macro from the `carryin` argument. Most tests in this chunk use `carryin` value `0`.
- CCMP/CCMN tests override the usual carry-in-only setup by embedding `msr nzcv,x24` in the instruction string and passing `(initial_nzcv << 28)` as an operand. They then read final NZCV into `x23`, which becomes the reported destination.
- Register aliases in the instruction strings intentionally mix `x` and `w` names. For 32-bit operations, the surrounding macro still often passes `x` register clobbers and prints 64-bit values, letting the output expose architectural zero-extension behavior from writes to `w` registers.
- `bfm` tests use `mov x3, x5` before the tested instruction, so destination-before-operation state is part of the test input. This is important because bitfield insert/merge depends on the old destination value.

## Dependencies

- The chunk depends on the earlier file header for includes, typedefs, and all `TESTINST*` macro definitions.
- It depends on an AArch64 assembler/compiler accepting the embedded instruction mnemonics and register syntax.
- The intended build path uses `aarch64-linux-gnu-gcc -Wall -g -O0`, with `TEST_BFM` optionally set to `0` or `1`.
- Runtime behavior depends on an ARM64 execution environment or emulator capable of executing system flag accesses (`msr nzcv`, `mrs nzcv`) and all tested integer instructions.
- Output shape depends on `printf` calls in the macros and on `stdio`.

## Risks and Edge Cases

- The chunk starts inside a huge generated `TEST_BFM` sequence. Any reader or tool slicing only this chunk will not see the opening `#if TEST_BFM` or the earlier `UBFM(32)/SBFM(32)/BFM(32)` headings.
- Compile time and output size are intentionally large when `TEST_BFM=1`; the file header warns that these bitfield tests are expensive.
- The repeated `#define PRE` and `#define POST` blocks are textually reused for several CCMP/CCMN sections without local `#undef`. They appear intended to be identical, but macro redefinition diagnostics depend on preprocessor behavior and exact replacement-list equivalence.
- Inline assembly uses fixed architectural register names in clobbers. Any change to register names, operand ordering, or clobber lists can silently invalidate tests or make the compiler allocate conflicting registers.
- Some test operands use negative integer constants and unsigned hex constants in macro arguments. The printed values cast to `ULong`, while the assembler receives compiler register operands; preserving intended 32-bit versus 64-bit interpretation is essential.
- Division cases intentionally include divide-by-zero and signed overflow edge cases. ARM64 integer divide defines these results architecturally, so these are valid instruction tests, not C arithmetic operations.

## Unresolved Cross-Chunk References

- Definition of `test_arith()` begins before line 7881, so this chunk only shows its tail and closing brace.
- `TESTINST1` through `TESTINST4` are defined before the chunk and must be consulted to fully understand output formatting, register initialization, NZCV handling, and clobbers.
- The opening of the `TEST_BFM` preprocessor block and most of the 64-bit and 32-bit bitfield generated cases are before this chunk.
- The exact generated coverage strategy for immediate combinations in the BFM/UBFM/SBFM sections is not fully visible from this tail slice alone.
- No final per-file merged report is written here.

