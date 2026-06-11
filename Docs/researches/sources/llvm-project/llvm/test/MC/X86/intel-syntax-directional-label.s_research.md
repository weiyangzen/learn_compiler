# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-directional-label.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-directional-label.s`
Purpose: verify numeric directional labels like `1f` work under Intel syntax on Darwin. Important symbols/config: `.intel_syntax`, `jge 1f`, and expected temp label `Ltmp0` in output. Integration role: parser/printer integration for label resolution, not encoding novelty; risk/study note: small historical regression (`rdar://14961158`).
