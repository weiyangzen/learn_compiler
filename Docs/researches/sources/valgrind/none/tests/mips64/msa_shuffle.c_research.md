# Research: sources/valgrind/none/tests/mips64/msa_shuffle.c

## Purpose

`msa_shuffle.c` is a Valgrind none-test for MIPS SIMD Architecture shuffle, interleave, pack, slide, splat, vector-shuffle, and element-insert instructions. It executes the real MSA instructions with varied operands and prints the resulting 128-bit vectors so the MIPS64/MSA implementation can be regression-tested.

The test emphasizes lane rearrangement semantics across byte, halfword, word, and doubleword element widths, including immediate-index and general-register-index instruction forms.

## Important APIs and Data Structures

- `data[32]` is the 128-bit vector input corpus represented as 16 pairs of `unsigned long long` words.
- `data32[64]` supplies scalar 32-bit general-register values for indexed splat forms that use a GPR as an element selector.
- `out[2]` receives one stored 128-bit MSA destination vector after each instruction.
- `TEST_3R(instruction, offset1, offset2, WD, WS, WT)` tests vector-vector shuffle forms such as `ilvev.*`, `ilvl.*`, `ilvod.*`, `ilvr.*`, `pckev.*`, `pckod.*`, `sld.*`, and `vshf.*`.
- `TEST_3IR(instruction, offset1, offset2, WD, WS, RT)` tests indexed forms where a vector source is indexed by a scalar register, used for `splat.*`.
- `TEST_ELM(instruction, offset, WD, WS, n)` tests element-immediate forms such as `splati.*`.
- `TEST_I8(instruction, offset, WD, WS, imm)` tests immediate shuffle/slide forms such as `shf.*` and `sldi.*`.
- `TEST_INSVE(instruction, offset, WD, WS, n)` tests element insertion forms `insve.*`, copying element zero from a source vector into a selected destination element.

## Control Flow

`main()` compiles the instruction body only when `__mips_msa` is defined. In the MSA path, it invokes macro-generated tests in a fixed sequence covering the shuffle families and all element widths. Without MSA, it prints `This test requires MSA extension.` and returns.

The macros share a consistent execution shape. They load the `data` base into `$t0`, load one or two source vectors with `ld.d`, initialize the destination register by loading and inverting a vector with `xori.b`, execute the target instruction, store the destination register to `out` with `st.d`, and print the instruction spelling plus result and source values. `TEST_3IR` also loads a 32-bit scalar selector from `data32` with `lw` before issuing the indexed MSA instruction.

The instruction inventory includes interleave operations (`ilvev.*`, `ilvl.*`, `ilvod.*`, `ilvr.*`), pack operations (`pckev.*`, `pckod.*`), slide operations (`sld.*`, `sldi.*`), immediate shuffle operations (`shf.b`, `shf.h`, `shf.w`), vector shuffle operations (`vshf.*`), scalar-index and immediate splats (`splat.*`, `splati.*`), and element insertion (`insve.*`).

## Dependencies

The C-level dependency is `<stdio.h>`. The execution dependency is a MIPS toolchain and runtime that support the MSA ASE, MSA vector registers, `ld.d`/`st.d`, and all shuffle instruction mnemonics used in the macro invocations.

The file depends on GNU C inline assembly conventions, MIPS register names, and the compiler-defined `__mips_msa` feature macro. It has no dependencies on local headers or helper functions.

## Integration Points

This file integrates as a standalone Valgrind MIPS64/MSA none-test. Its printed stdout is the stable observable output used by the test harness. It is especially relevant to Valgrind components that decode MSA shuffle opcodes, interpret vector lane numbering, implement byte/halfword/word/doubleword element selection, and preserve vector register state across guest instructions.

The scalar-index cases provide an integration point between ordinary MIPS GPR state and MSA vector execution because `splat.*` reads a selector from a scalar register while producing a vector result.

## Risks

Shuffle instructions are highly sensitive to element numbering, endian presentation, and immediate-field interpretation. A baseline update can accidentally encode an endian or lane-order mistake if the `out[1]`/`out[0]` print order is misread.

The inline assembly marks `$t0` and `memory` as clobbered but not the concrete `w*` registers, which is typical for these hand-written instruction tests but relies on the macro body containing all vector state effects needed for the printed result. The destination pre-inversion is important for instructions like `insve.*` that update only part of a vector.

`TEST_3IR` uses `lw` from `data32`; bad offsets or changes to the selector corpus could silently reduce coverage of index masking and boundary behavior. All vector offsets must remain aligned and within `data`.

## Test and Build Signals

Build should succeed on MIPS/MSA configurations and should compile the fallback message path elsewhere. Assembler errors are strong signals that a toolchain lacks an instruction form or the test is being built for the wrong ISA feature set.

Runtime signals include deterministic stdout, no illegal-instruction failures, and matching expected output for every shuffle family. High-value regression indicators are mismatches in `vshf.*`, `shf.*`, `sldi.*`, `splat.*`, and `insve.*`, because those instructions combine lane selection, immediate decoding, and partial destination preservation.
