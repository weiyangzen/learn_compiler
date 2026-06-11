# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvt.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvt.s`
Purpose: positive MC coverage for SME2 `sqcvt` encodings, assembly syntax, disassembly, and feature gating. It exercises narrowing signed saturating convert forms from `{z?.s,z?.s}` or 4-register `.s/.d` groups into `z?.h` or `z?.b`.
Important symbols/configuration: the `RUN:` lines drive `llvm-mc`, `llvm-objdump`, `FileCheck`, and a re-disassembly round-trip; all cases require `-mattr=+sme2`, and the expected fallback without SME2 is `<unknown>`.
Dependencies/integration: depends on AArch64 SME2 assembler/parser, encoder, decoder, and pretty-printer normalization of register-list formatting.
Risks/study notes: this file is heavily encoding-bit oriented, so small opcode/layout changes will break many checks; it covers success paths only, so operand-shape rejection lives elsewhere.
