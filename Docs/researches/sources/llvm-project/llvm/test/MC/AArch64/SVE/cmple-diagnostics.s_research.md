# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple-diagnostics.s`
Negative coverage for `cmple`, which is partly an aliasing surface over other compare opcodes. It checks restricted predicates, `/z` requirement, width compatibility, signed immediate bounds `[-16,15]`, and movprfx unpredictability, protecting both parser validation and alias-specific range checks.
