# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/svdot.s`
- Purpose: broad positive test matrix for SME2 `svdot`, including several element-width and accumulator-width families.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`, so some forms depend on both SME2 and SME i16/i64 support. Standard round-trip and unknown-opcode checks are present.
- Visible instruction space: `za.s` with `vgx2` halfword sources and halfword lanes, `za.s` with `vgx4` byte sources and byte lanes, and `za.d` with `vgx4` halfword sources. Both scalar-vector and vector-list/vector-list forms are covered, plus canonicalization of omitted `vgxN`.
- Dependencies/integration: stresses parser/encoder/decoder for many operand classes, wrapped register ranges, list normalization, and feature-bit interaction.
- Risks: this is one of the densest files in the subset; duplication makes it comprehensive but hard to maintain, and exact printed canonical forms are part of the assertion surface.
- Study notes: treat this as the reference grid for `svdot` operand families. The opcode field changes correlate with accumulator width (`za.s` vs `za.d`), source element width (`.h` vs `.b`), and whether the third operand is a single vector, indexed lane, or vector list.
