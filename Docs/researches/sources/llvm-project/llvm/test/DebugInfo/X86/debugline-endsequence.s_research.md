# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debugline-endsequence.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debugline-endsequence.s`
Purpose: checks MC’s open line-table handling when multiple text sections rely on section-end labels to emit `end_sequence`. Two sections (`.text.f1`, `.text.f2`) each use `.loc`; expected output has two `end_sequence` rows at the same address boundary semantics. Dependency is `llvm-mc` line table generation and dwarfdump printing. Risk: section-splitting bugs can lose or duplicate end markers.
