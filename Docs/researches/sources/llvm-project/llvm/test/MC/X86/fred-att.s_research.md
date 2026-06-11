# Research: sources/llvm-project/llvm/test/MC/X86/fred-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/fred-att.s`
Purpose: AT&T encoding and mode-gating test for FRED return instructions. Important symbols/config: `erets` and `eretu`, plus a 32-bit negative path checked via `ERROR-COUNT-2`. Integration role: validates recognition of new opcodes and 64-bit-only availability; risk/study note: minimal feature smoke test.
