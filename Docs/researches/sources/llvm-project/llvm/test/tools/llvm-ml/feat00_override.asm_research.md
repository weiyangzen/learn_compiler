# Research: sources/llvm-project/llvm/test/tools/llvm-ml/feat00_override.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/feat00_override.asm`
Purpose: verifies user-defined `@feat.00` overrides the automatic one. Important symbols/configuration: assigns `@feat.00 = 99`, expecting a `Static` absolute symbol with that value regardless of `/safeseh`. Dependencies/integration: front-end symbol assignment must suppress implicit feature synthesis. Risks/study notes: useful for precedence rules between built-in metadata and user symbols.
