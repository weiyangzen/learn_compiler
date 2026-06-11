# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlal.s`
Positive assembler/disassembler coverage for `bfmlal` under `+sme2`. It exercises many operand shapes: plain vector operands, indexed lanes, `vgx2`/`vgx4` grouped lists, and list-vs-list forms; aliases like `{z0.h - z1.h}` are checked to canonicalize to explicit lists in `CHECK-INST`. Dependencies are the standard LLVM MC test pipeline (`llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`) plus feature gating via `-mattr=+sme2`; the `CHECK-UNKNOWN` path verifies decoding failure when SME2 is disabled. Main risk surface is encoding drift across many similar forms and alias canonicalization regressions; study note: this file is effectively the operand/encoding matrix for BF16 matrix long-accumulate into `za.s`.
