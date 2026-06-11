# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/udot.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/udot.s`
- Purpose: extremely broad positive coverage for SME2 `udot` across most operand families visible in this subset.
- Important symbols/config: requires `-mattr=+sme2,+sme-i16i64`; uses the standard MC/objdump/round-trip harness. `CHECK-INST` also verifies canonicalization of shorthand list syntax into normalized printed forms.
- Visible instruction space: `za.s` and `za.d` accumulators; `vgx2` and `vgx4`; halfword and byte source element types; direct vector, indexed-lane, and vector-list/vector-list variants; single-list and paired-list operands; wrapped register ranges such as `{z31.h - z2.h}` and shorthand omissions of explicit `vgxN`.
- Dependencies/integration: this is a high-value integration test for AArch64 SME2 parser, feature gating, encoder/decoder tables, canonical printer, and object disassembly.
- Risks: because the file is massive and repetitive, maintenance cost is high and failures may be noisy; exact output spelling is heavily locked in.
- Study notes: this is the best study artifact in the subset for understanding SME2 operand taxonomy. Read it by grouping on accumulator width first (`za.s` vs `za.d`), then on element width (`.h` vs `.b`), then on source style (plain vector, lane-indexed, grouped-list, grouped-list-to-grouped-list).
