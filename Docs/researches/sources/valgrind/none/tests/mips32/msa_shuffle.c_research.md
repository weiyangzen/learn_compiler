# Research: sources/valgrind/none/tests/mips32/msa_shuffle.c

## Purpose

This file is a standalone MIPS32 MSA shuffle/interleave/pack/splat test driver. It exercises vector rearrangement instructions with deterministic data and prints each instruction result, giving Valgrind's MIPS32 MSA implementation a broad stdout-based behavioral oracle. The executable path is enabled only under `__mips_msa`.

## Important APIs/Data Structures

- `data[32]` is the 128-bit vector input corpus, addressed as byte offsets and loaded through `ld.d`.
- `data32[64]` supplies 32-bit scalar register values for indexed shuffle forms such as `sld.*` and `splat.*` when the element selector comes from a GPR.
- `out[2]` stores the 128-bit destination vector after each instruction.
- `TEST_3R` covers three-vector operations: `ilvev.*`, `ilvod.*`, `ilvl.*`, `ilvr.*`, `pckev.*`, `pckod.*`, and `vshf.*`.
- `TEST_3IR` covers forms with two vector registers plus one scalar GPR index, including `sld.*` and `splat.*`.
- `TEST_ELM` covers immediate element selection forms such as `splati.*`.
- `TEST_I8` covers immediate shuffle/slide forms such as `shf.*` and `sldi.*`.
- `TEST_INSVE` covers insert-vector-element operations `insve.*`, where one element of `WD` is replaced with element zero from `WS`.

## Control Flow

`main` executes a flat list of macro invocations when MSA is available. Each macro loads source vectors, initializes and inverts the destination vector to expose partial-write issues, executes the selected MSA rearrangement instruction, stores `WD` into `out`, and prints the result plus operands or selector value. The call matrix uses 32 invocations for each instruction variant, covering byte, halfword, word, and doubleword lane sizes where applicable and intentionally mixing destination/source register overlap patterns.

## Dependencies

The only C header is `<stdio.h>`. Runtime behavior depends on MIPS MSA assembler support, the `w0` through `w31` register namespace, `ld.d` and `st.d`, and GCC-style inline assembly. Scalar-index cases also rely on standard MIPS GPR loads such as `lw` and scratch register `$t0`.

## Integration Points

This file fits into the Valgrind MIPS32 `none/tests` instruction validation suite. The integration contract is deterministic stdout for comparison with checked-in expected results. It does not call helper functions from other project files; any build integration is external and must provide a MIPS32 MSA-capable compiler/assembler configuration.

## Risks

The macros encode exact operand syntax, including MSA bracketed element selectors, so minor string changes can alter assembler parsing. Selector values in `data32` and immediate operands must remain within the valid element ranges for the corresponding lane width. Like the logical test, the printed 128-bit value is assembled from `out[1]` followed by `out[0]`, making output sensitive to intended memory layout and expected-file conventions.

## Test/Build Signals

On MSA-capable builds, the program emits deterministic lines for interleave, pack, slide, shuffle, splat, and insert-element instructions. Without `__mips_msa`, it prints `This test requires MSA extension.` Compile errors around bracket syntax or MSA register names indicate missing or incompatible MSA assembler support.
