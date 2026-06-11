# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf.s`
- Purpose: positive encoding/disassembly tests for `ucvtf`.
- Important symbols/config: standard SME2 MC harness; no extra feature flags beyond `+sme2`.
- Visible instruction space: 2-register and 4-register `.s` list-to-list conversions, including canonical printing of compact range syntax.
- Dependencies/integration: hits parser, encoder, decoder, and canonical pretty-printing for grouped SVE lists.
- Risks: narrow semantic scope because only `.s` outputs are represented in the visible file.
- Study notes: among these files, this is one of the simplest examples of pure list-to-list SME2 syntax without ZA tile operands.
