# Research: sources/llvm-project/llvm/test/tools/llvm-ml/feat00.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/feat00.asm`
Purpose: tests automatic emission of COFF `@feat.00` and `/safeseh` interaction. Important symbols/configuration: compares normal 32/64-bit outputs vs 32-bit `/safeseh`, and checks 64-bit `/safeseh` only warns. Dependencies/integration: ties assembler options to COFF absolute symbol semantics visible via `llvm-readobj`. Risks/study notes: `@feat.00` value encodes feature bits; this test anchors those defaults.
