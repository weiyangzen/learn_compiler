# Research: sources/valgrind/none/tests/mips64/msa_arithmetic.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f89cadbd5a81_0001: lines 1-5495
- chunk_d62daa621d36_0002: lines 5496-5794

## Synthesized Findings

### chunk_f89cadbd5a81_0001 lines 1-5495

# Chunk Research: chunk_f89cadbd5a81_0001

Source path: `sources/valgrind/none/tests/mips64/msa_arithmetic.c`
Line range: 1-5495

## Scope

This chunk is the opening and dominant slice of a Valgrind none-test for MIPS64 MSA arithmetic instructions. It defines fixed 128-bit test input data, shared output storage, three inline-assembly test macros, and most of `main`'s generated instruction cases under `#if defined(__mips_msa)`.

The chunk is not a complete translation unit by itself. It begins at the file start but ends in the middle of the `mini_s.w` immediate-minimum test block, before the non-MSA fallback, `#endif`, and `return 0` that appear later in the file.

## APIs And Data Defined

- `#include <stdio.h>` supplies `printf`.
- `unsigned long long data[32]` is a 256-byte table of paired 64-bit words. Each adjacent pair is loaded by MSA `ld.d` as one 128-bit vector value. The constants cover all-zero, all-one, sign-bit boundaries, repeated byte/halfword patterns, ascending bytes, mixed positive/negative-looking bit patterns, and small scalar edge values.
- `unsigned long long out[2]` is the shared 128-bit result buffer written by each test case with MSA `st.d` and then printed as two 64-bit hex words.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` emits one three-register MSA arithmetic instruction. It loads destination `WD` from `data + offset1`, inverts it with `xori.b` to precondition the destination, reloads source `WS` from `offset1`, loads `WT` from `offset2`, runs `instruction WD, WS, WT`, stores `WD` to `out`, and prints the instruction, destination result, and input vectors.
- `TEST_BIT(instruction, offset, WD, WS, n)` is the same harness shape for bit-immediate saturation instructions: one source vector from `offset`, one immediate `n`, and one printed source vector.
- `TEST_I5(instruction, offset, WD, WS, imm)` is the same harness shape for 5-bit immediate arithmetic/min/max instructions: one source vector from `offset`, one immediate `imm`, and one printed source vector.
- `int main(int argc, char **argv)` is defined in this chunk. `argc` and `argv` are unused. All visible test execution is gated by `#if defined(__mips_msa)`.

The visible test calls are generated in 32-case blocks, usually one case per MSA vector register `w0` through `w31`. The chunk contains 5,402 visible test invocations: 4,672 `TEST_3R`, 256 `TEST_BIT`, and 474 `TEST_I5`.

## Visible Instruction Coverage

The `TEST_3R` blocks cover these instruction families, mostly for byte, halfword, word, and doubleword element widths where the ISA provides them:

- Add/subtract and saturating variants: `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`, `subv`, `subs_s`, `subs_u`, `subsus_u`, `subsuu_s`.
- Absolute difference and averaging: `asub_s`, `asub_u`, `ave_s`, `ave_u`, `aver_s`, `aver_u`.
- Division and modulo: `div_s`, `div_u`, `mod_s`, `mod_u`.
- Dot-product and dot-product accumulate/subtract: `dotp_s`, `dotp_u`, `dpadd_s`, `dpadd_u`, `dpsub_s`, `dpsub_u`.
- Horizontal add/subtract: `hadd_s`, `hadd_u`, `hsub_s`, `hsub_u`.
- Multiply/add/subtract forms: `maddv`, `msubv`, `mulv`.
- Min/max forms: `max_a`, `max_s`, `max_u`, `min_a`, `min_s`, `min_u`.

The `TEST_BIT` blocks cover `sat_s` and `sat_u` for `.b`, `.h`, `.w`, and `.d`, with immediate bit counts selected per case.

The `TEST_I5` blocks visible in this chunk cover `addvi`, `maxi_s`, `maxi_u`, `mini_s.b`, `mini_s.h`, and the first 26 cases of `mini_s.w`. The final six `mini_s.w` cases and later immediate families are outside this chunk.

## Control Flow

Runtime control flow is intentionally flat:

1. `main` enters.
2. If `__mips_msa` is not defined, no visible branch body is present in this chunk; the fallback is outside the line range.
3. If `__mips_msa` is defined, the program executes each macro-expanded test in source order.
4. Each macro performs inline assembly, stores the resulting vector into `out`, and immediately prints a deterministic line describing the instruction, operands, and result.

There are no loops, function calls other than `printf`, heap allocations, or C-level conditionals inside the visible MSA path. Repetition is represented by generated source lines rather than loops so that each test has fixed register operands and immediate literals acceptable to the assembler.

Within each macro expansion, the inline assembly sequence is also linear: save assembler options with `.set push`, select `.set noreorder`, move the C `data` pointer to `$t0`, load vector registers with `ld.d`, optionally poison the destination via `xori.b`, execute the requested instruction, move the C `out` pointer to `$t0`, store with `st.d`, and restore assembler state with `.set pop`.

## State And Data Effects

- `data` is read-only by convention in this file, although it is not declared `const`. All macro expansions use it as an input vector table.
- `out` is overwritten on every test case. It only holds the most recent instruction result and is consumed immediately by the following `printf`.
- MSA vector registers `w0` through `w31` are intentionally used as explicit operands across the generated cases. Some cases alias destination and source registers, such as tests where `WD`, `WS`, and/or `WT` are the same register, to exercise instruction behavior under operand overlap.
- `$t0` is used as a temporary scalar address register in every inline assembly block and is listed as clobbered.
- The inline assembly has a `memory` clobber and is `volatile`, so the compiler should not remove or reorder the test instruction blocks across memory effects.
- `xori.b WD, WD, 0xff` preconditions the destination before reloading sources. For normal non-accumulating instructions this helps catch implementations that incorrectly depend on the old destination. For dot-product accumulate/subtract and multiply-add/subtract instructions, this preloaded destination is part of the accumulator input and therefore part of the test vector.
- Printed result order is `out[1]` followed by `out[0]`, matching the file's convention for displaying the 128-bit vector as high 64 bits then low 64 bits.

## Dependencies

- Requires a MIPS toolchain that accepts MSA register names and instructions in inline assembly.
- Requires the target build to define `__mips_msa` for the MSA instruction stream to compile and run. Without it, the file's fallback path is outside this chunk.
- Depends on GNU-style C inline assembly syntax, including stringized operands, clobber lists, and assembler directives `.set push`, `.set noreorder`, and `.set pop`.
- Depends on MSA load/store instructions `ld.d` and `st.d`, byte xor `xori.b`, and all tested arithmetic opcodes being accepted for their element-width suffixes.
- Depends on Valgrind's MIPS64/MSA test infrastructure outside this file to compile the test, run it under the relevant tool, and compare stdout against expected output.
- The file does not include Valgrind-private headers in this chunk; its direct C library dependency is only `stdio.h`.

## Risks And Invariants

- The macro parameters are inserted directly into assembly text. Instruction names, register names, immediates, and offsets must remain compile-time literals with syntax valid for the MIPS assembler.
- Offsets are byte offsets into `data` and are expected to address complete 128-bit vector pairs. Visible offsets are multiples of 8 from `0` through `240`; each macro prints `data[offset / 8]` and `data[offset / 8 + 1]`, so an offset of `248` would overrun the 32-element table. No visible case uses `248`.
- `ld.d` loads two doubleword lanes from the given address. If the target or assembler requires stricter alignment than the C object layout guarantees, the test depends on `unsigned long long data[32]` being suitably aligned for the generated MSA loads.
- The output is intentionally huge and order-sensitive. Reordering lines, changing register allocation, or replacing generated cases with loops would change diagnostics and may break expected-output files even if instruction semantics are unchanged.
- The destination poisoning is part of the test contract. Removing it would reduce coverage for accumulator-style instructions and for stale-destination bugs.
- The inline assembly clobber list names `$t0` and `memory` but does not list vector registers as clobbers. Because the vector registers are named explicitly inside opaque assembly text, this pattern relies on each macro expansion being self-contained and on no surrounding C code depending on MSA register contents.
- `data` is mutable global storage even though the test treats it as constant. External writes are not present in this chunk, but accidental future writes would alter every expected result.
- The non-MSA branch and function epilogue are not visible here, so this chunk alone cannot validate full preprocessor balance or final return behavior.

## Unresolved Cross-Chunk References

- Lines after 5495 finish the `mini_s.w` block with `w26` through `w31`, then cover `mini_s.d`, `mini_u`, and `subvi` immediate instruction families.
- The closing `#else`, fallback `printf("This test requires MSA extension.\n")`, `#endif`, `return 0`, and closing brace for `main` are outside this chunk.
- Expected-output files and test harness metadata are outside this chunk, so the exact golden stdout contract cannot be verified from this slice alone.
- The Valgrind implementation being tested, especially MIPS64 MSA instruction decoding and execution semantics, is outside this file.
- Any build-system flags that define `__mips_msa`, select MIPS64 ABI, or enable the relevant assembler mode are external to this chunk.


### chunk_d62daa621d36_0002 lines 5496-5794

# Chunk Research: chunk_d62daa621d36_0002

Source: `sources/valgrind/none/tests/mips64/msa_arithmetic.c`
Line range: 5496-5794

## Scope

This chunk is the tail of `main` in the MIPS MSA arithmetic test. It starts in the final six `mini_s.w` immediate-minimum test cases, covers complete `mini_s.d`, `mini_u.{b,h,w,d}`, and `subvi.{b,h,w,d}` test groups, then closes the `#if defined(__mips_msa)` conditional and returns from `main`.

The chunk consists entirely of `TEST_I5(...)` invocations plus the non-MSA fallback `printf`, preprocessor close, and function return/brace. There are no local helper definitions in this range.

## APIs and Macro Surface

- `TEST_I5(instruction, offset, WD, WS, imm)` is the only test macro used in lines 5496-5789. It is defined earlier in the file and expands to one inline assembly block followed by one formatted `printf`.
- The macro API takes:
  - an instruction string such as `"mini_s.d"` or `"subvi.w"`;
  - a byte offset into the global `data` array;
  - MSA destination and source registers `WD` and `WS`;
  - a literal immediate operand.
- For each invocation, the macro loads a 128-bit vector from `data + offset` into `WD`, inverts `WD` with `xori.b`, reloads `WS` from the same offset, executes the requested MSA immediate instruction as `instruction $WD, $WS, imm`, stores `WD` into global `out`, and prints the resulting destination vector plus the source vector.
- The non-MSA path at lines 5790-5792 calls `printf("This test requires MSA extension.\n")`.
- `main` returns `0` at line 5793.

## Instruction Coverage in This Chunk

The visible `TEST_I5` groups are:

- `mini_s.w`: 6 trailing word-lane signed immediate minimum tests, completing the group that began before this chunk.
- `mini_s.d`: 32 doubleword-lane signed immediate minimum tests.
- `mini_u.b`: 32 byte-lane unsigned immediate minimum tests.
- `mini_u.h`: 32 halfword-lane unsigned immediate minimum tests.
- `mini_u.w`: 32 word-lane unsigned immediate minimum tests.
- `mini_u.d`: 32 doubleword-lane unsigned immediate minimum tests.
- `subvi.b`: 32 byte-lane immediate subtract tests.
- `subvi.h`: 32 halfword-lane immediate subtract tests.
- `subvi.w`: 32 word-lane immediate subtract tests.
- `subvi.d`: 32 doubleword-lane immediate subtract tests.

The test pattern is one generated case per destination register `w0` through `w31` for each complete instruction variant. Most groups use offsets `0, 8, 16, ..., 240` for `w0` through `w30`, then a non-sequential offset for `w31`. The offset is still 8-byte aligned and indexes a 128-bit vector pair through `data[offset / 8]` and `data[offset / 8 + 1]`.

## Control Flow

Control flow is linear. When compiled with `__mips_msa` defined, execution enters this chunk from earlier test groups, runs each `TEST_I5` case in source order, reaches `#endif`, and returns `0`.

Each macro invocation is an isolated inline assembly sequence:

1. Move the address of global `data` into `$t0`.
2. Load `WD` from the selected 128-bit vector.
3. Invert `WD` bytewise as a destination prefill.
4. Load `WS` from the same selected vector.
5. Execute the named MSA immediate arithmetic instruction.
6. Move the address of global `out` into `$t0`.
7. Store the destination vector to `out`.
8. Print the observed result and source data.

If `__mips_msa` is not defined, none of the MSA tests are compiled; this chunk only prints the skip message and returns success.

## State and Data Dependencies

- Reads global `data[32]`, declared earlier as 32 `unsigned long long` values. The largest offset in this chunk is `240`, so the macro reads `data[30]` and `data[31]`, staying within the 256-byte backing array.
- Writes global `out[2]` after every test invocation. `out` is overwritten each time and is used immediately for printing.
- Uses MSA vector registers `w0` through `w31` directly in inline assembly. These are architectural vector registers, not C variables.
- Uses MIPS GPR `$t0` as a temporary address register and declares `"t0"` plus `"memory"` as clobbers through the macro.
- `WD == WS` appears in some cases, for example `w30, w30` and lanes where the destination/source are intentionally the same. Those cases test in-place instruction behavior. The macro reloads `WS` after the destination prefill, so when `WD` and `WS` alias, the source load overwrites the prefill before executing the instruction.
- `w0` is used as a normal MSA vector register. It should not be confused with MIPS GPR `$zero`.

## Immediate Semantics Visible Here

- `mini_s.*` uses signed 5-bit immediates. This chunk includes boundary-relevant values such as `-16`, `-15`, `15`, and mixed negative/positive immediates.
- `mini_u.*` uses unsigned 5-bit immediates in the visible range `0..31`, including boundary values `0` and `31`.
- `subvi.*` also uses immediates in the visible range `0..31`, including `0`, which is useful for confirming the subtract-immediate identity case for affected lanes.

## External Dependencies

- Requires a compiler/assembler that accepts MIPS MSA inline assembly and register names `$w0` through `$w31`.
- Requires the `__mips_msa` feature macro for the test body to compile. Without it, the file intentionally compiles only the fallback message.
- Depends on the earlier `TEST_I5` macro definition and the global `data`/`out` declarations.
- Depends on `stdio.h` for `printf`.
- Runtime behavior is architecture-specific and intended for Valgrind's MIPS64 MSA test coverage.

## Risks and Edge Cases

- The chunk begins mid-group at line 5496. A per-file interpretation of `mini_s.w` coverage must merge with the preceding lines 5470-5495 to see the full 32-case group.
- The macro emits instruction names from string literals into inline assembly. Typos in an instruction literal would become assembler failures, not C type errors.
- Output correctness is validated externally by expected stdout or harness comparison; this file itself only prints results and does not assert.
- The destination prefill with `xori.b` helps expose missing writes for non-aliasing cases, but aliasing `WD == WS` cases necessarily reload the same register as the source before the instruction. Those cases still cover legal in-place semantics but do not preserve the prefill sentinel.
- The inline assembly uses `.set noreorder`; assembler or ABI differences around MSA support could affect build portability.
- The test assumes all selected offsets identify full 128-bit vectors in `data`. This is true for the visible offsets because they are 8-byte aligned and no greater than `240`.

## Unresolved Cross-Chunk References

- `TEST_I5` is defined before this chunk; its full behavior is required to understand the generated assembly and print format.
- The global `data` and `out` declarations are before this chunk and provide the backing vectors and result buffer.
- The `main` function and the surrounding `#if defined(__mips_msa)` begin before this chunk.
- `mini_s.w` coverage begins before this range; only its last six invocations are visible here.
- Any expected-output files, build-system rules, or Valgrind harness logic that consume the printed output are outside this chunk.

