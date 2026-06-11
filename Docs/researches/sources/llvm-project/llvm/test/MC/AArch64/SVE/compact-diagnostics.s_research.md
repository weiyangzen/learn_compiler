# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/compact-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/compact-diagnostics.s`
Negative test for `compact`, focusing on restricted predicate syntax, allowed element widths, feature gating (`sme2p2`/`sve2p2` for `.b/.h`), and movprfx unpredictability. This file is notable because it mixes operand validation with architecture-version gating, not just SVE on/off checks.
