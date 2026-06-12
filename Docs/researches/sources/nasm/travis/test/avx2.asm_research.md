# Research: sources/nasm/travis/test/avx2.asm

## Purpose

This file is a large NASM regression corpus for AVX2 instruction encoding. It is adapted from GNU gas i386/x86-64 AVX and AVX2 tests and checks that NASM accepts Intel-syntax AVX2 forms and emits the byte sequences recorded beside each instruction.

The file covers 1,572 `testcase` rows. Coverage starts in 32-bit mode, then includes x86-64 sections, and exercises gather instructions, integer vector permutations, broadcasts, blends, variable shifts, mask moves, conversions, packed arithmetic, and related AVX2 integer/vector encodings.

## Important APIs/Data Structures

The central local API is the two-argument NASM macro:

- `testcase expected_bytes, source_instruction`: emits `db expected_bytes` when `BIN` is defined.
- The same macro assembles `source_instruction` when `SRC` is defined.

Each testcase therefore stores a paired oracle: the expected machine-code byte list and the NASM source form that should encode to the same bytes. The main data structures are not runtime structures; they are the byte arrays, register operands, memory operands, immediates, VEX prefixes, and mode directives consumed by the assembler.

## Control Flow

Assembly proceeds linearly. NASM defines `testcase`, sets a mode with `bits 32` for the first groups, and later uses x86-64 test groups from the same gas-derived corpus. For each `testcase`, preprocessing chooses one branch:

- With `-DSRC`, NASM assembles the instruction syntax into output bytes.
- With `-DBIN`, NASM emits the listed bytes directly.

The companion JSON for this work item invokes the source-assembly path, so the normal regression path checks whether the instructions assemble to the expected binary output.

## Dependencies

The file depends on NASM's preprocessor, `bits` mode handling, VEX encoding logic, register tables, memory operand parser, and AVX2 instruction definitions. The operand syntax also depends on NASM size keywords such as `BYTE`, `WORD`, `DWORD`, `QWORD`, `OWORD`, and `YWORD`, plus Intel memory forms such as scaled index addressing and signed displacements.

The comments identify the input corpus as gas-derived, but this file is self-contained for the NASM test runner: the test oracle is embedded directly in the `testcase` byte lists.

## Integration Points

This file is integrated by `sources/nasm/travis/test/avx2.json`, which names `avx2.asm` as the source and expects `avx2.bin` as output. The test runner supplies options, output file naming, and comparison behavior. NASM's instruction encoder is the component under test.

Changes to AVX2 opcode tables, VEX prefix selection, 32-bit versus 64-bit addressing, vector register class validation, memory-size inference, or optimization-level encoding choices can all surface as binary diffs in this test.

## Risks

The file is intentionally broad and repetitive, so a small encoding-table change can cause many failures. Duplicated rows appear in the imported corpus; removing them may look like cleanup but can weaken coverage if the duplicates were preserving gas parity or repeated mode cases.

Risk is highest around gather forms, mixed XMM/YMM index operands, immediate operands, memory operand sizes, signed displacements, and mode transitions. Because this is an encoding test, semantic execution of AVX2 instructions is not checked.

## Test/Build Signals

The expected signal is successful assembly of `avx2.asm` through the JSON entry and generation of `avx2.bin` with stable bytes. The file uses `-DSRC` in the listed JSON, so failures normally indicate a parser or encoder regression. A useful local check is to run the NASM Travis test harness for the `avx2` id or assemble with the same JSON options and compare the produced binary against the tracked target.
