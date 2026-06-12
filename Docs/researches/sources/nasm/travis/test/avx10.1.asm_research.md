# Research: sources/nasm/travis/test/avx10.1.asm

## Purpose

`avx10.1.asm` is a byte-exact NASM regression fixture for AVX10.1 and related EVEX/VEX instruction encodings. Each `testcase` row pairs an expected byte sequence with one assembly statement. By compiling the same file in source-emitting and byte-emitting modes, the test can verify that NASM's encoder produces the exact bytes listed in the fixture.

The file targets 64-bit assembly and covers half-precision vector/scalar operations, EVEX masking and zeroing, broadcast memory forms, SAE/rounding forms, extract/insert lane instructions, complex half-precision multiply operations, and shuffle families.

## Important APIs and Data Structures

- The leading test directive comment records a standalone invocation shape: `Testname=avx10.1`, binary output `avx10.1.bin`, `-O0`, and `-DSRC`.
- `%macro testcase 2` is the central abstraction. Under `BIN`, it emits the first argument with `db`; under `SRC`, it emits the second argument as an instruction.
- `bits 64` fixes the encoding mode for registers, addressing, EVEX/VEX prefixes, and the few rows that intentionally use address-size override bytes.
- The first macro argument is a brace-wrapped byte list, for example EVEX prefixes beginning with `0x62` or VEX prefixes beginning with `0xc4`.
- The second macro argument is the NASM instruction spelling, often with explicit `{evex}` or `{vex}` decorators, mask operands such as `{k7}` and `{z}`, broadcast forms such as `{1to8}`, immediate operands like `0x55`, and rounding/SAE decorators.
- Covered instruction families include `VMAXPH`, `VMINPH`, `VRNDSCALEPH`, `VRNDSCALESH`, `VCVTPS2PHX`, `VADDPH`, `VEXTRACT*`, `VFCMULCPH`, `VFMULCPH`, scalar half FMA forms, `VINSERT*`, `VMAXSH`, `VMINSH`, `VSHUFF*`, and `VSHUFI*`.

## Control Flow

Assembly starts by defining `testcase`, selecting 64-bit mode, and then processing hundreds of independent test rows. The macro chooses one of two behaviors based on preprocessor definitions: `-DSRC` assembles the instruction operand, while `-DBIN` emits the expected bytes directly.

The paired JSON runs the source mode with optimization enabled to produce the normal output and runs a second `-O0 -DBIN` variant against the same test reference without updating it. This structure lets the fixture compare generated instruction bytes with the explicit `db` byte stream embedded in the first macro argument.

The rows are grouped by instruction class. Early rows cover basic AVX10.1 half-precision arithmetic and conversion encodings. Middle rows stress EVEX/VEX extract and insert families across XMM/YMM/ZMM sources, register and memory destinations, masks, and immediate lane selectors. Later rows cover complex half-precision multiply/FMA scalar forms, min/max scalar half forms, and 32/64-bit shuffle families with register, memory, broadcast, mask, and zeroing combinations.

## Dependencies

This file depends on NASM's preprocessor, the `db` directive, 64-bit x86 parser state, and the encoder tables for VEX and EVEX instructions. It specifically depends on support for AVX10.1 half-precision mnemonics, AVX-512-style masks and zeroing, memory-size keywords (`oword`, `yword`, `zword`, `word`, `dword`, `qword`), broadcast syntax, rounding/SAE decorators, and explicit `{evex}`/`{vex}` prefix selection.

Its direct harness dependency is `sources/nasm/travis/test/avx10.1.json`, which supplies the `SRC` and `BIN` defines and controls optimization level. The source intentionally avoids external symbols; addressing forms such as `[rax+r14*8+0x10]`, `[rbp+r14*2+0x8]`, `[rcx]`, `[rax]`, and `[eax]` are fixed encoding probes.

## Integration Points

- The `testcase` macro is the integration boundary between human-readable instruction coverage and byte-exact expected output.
- `-DSRC` integrates with NASM's real instruction encoder; `-DBIN` integrates with the expected byte stream embedded in the file.
- The JSON manifest's first test uses `-Ox -DSRC`; the second uses `-O0 -DBIN` with `ref: "avx10.1"` and `update: false`, tying both macro modes to one reference identity.
- Explicit `{evex}` and `{vex}` decorators exercise parser and encoder prefix-selection paths that might otherwise be hidden by automatic encoding choice.
- Mask, broadcast, SAE, immediate, and address-size rows connect this fixture to multiple opcode-table fields beyond just mnemonic lookup.

## Risks

The byte lists and instruction spellings must stay synchronized. Editing one side of a `testcase` row without the other can create a false regression or, worse, bless an incorrect encoding if reference update rules are misused. The macro also means the file's behavior changes completely based on `SRC` versus `BIN`; running it without either define would assemble no test payload.

Duplicate-looking rows are often intentional because they test aliases, alternate operand elision, or repeated generator output across forms. Removing duplicates mechanically could reduce coverage. The fixture is also sensitive to optimization-level differences: the source mode is driven by `-Ox` in the JSON, while the byte mode is `-O0`; changing those options can alter relaxation or encoding selection assumptions.

Because this is a flat binary encoding test, it is strong for opcode bytes but does not validate runtime instruction semantics. It also assumes the parser accepts all AVX10.1 syntax forms used here; diagnostic wording and CPU-feature gating are outside this file's main purpose.

## Test and Build Signals

A passing signal is that the JSON-driven test assembles the `SRC` mode into `avx10.1.bin` and that the `BIN` mode's explicit `db` stream matches the same reference. Encoder regressions usually appear as a binary mismatch at a specific `testcase` row; parser regressions appear as unknown-instruction, invalid-operand, or decorator syntax diagnostics.

Useful maintenance signals include preserving successful assembly under `bits 64`, keeping the `testcase` macro two-argument contract intact, and checking that new AVX10.1 rows include both exact bytes and the source instruction form. Rows with `{evex}`, `{vex}`, masks, broadcasts, SAE/rounding, and address-size override bytes are especially valuable when opcode-table prefix fields change.
