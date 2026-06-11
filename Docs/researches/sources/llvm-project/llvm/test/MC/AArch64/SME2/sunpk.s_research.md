# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sunpk.s`
- Purpose: positive encoding/disassembly test for SME2 `sunpk` unpack/sign-extend forms.
- Important symbols/config: standard assemble/disassemble/round-trip harness with `+sme2`; `CHECK-UNKNOWN` verifies opcodes are unknown without SME2.
- Visible instruction space: single-source unpack from `.b->.h`, `.h->.s`, `.s->.d`, plus grouped-list forms from two input vectors into four output vectors.
- Dependencies/integration: exercises parser, encoder, decoder, and canonical printer for vector-list spellings such as `{z0.h - z1.h}` printing as `{ z0.h, z1.h }`.
- Risks: only valid cases are covered; it assumes current printer normalization and exact opcode bytes.
- Study notes: this file is a compact reference for how `sunpk` scales element width and how grouped source/destination list sizes relate.
