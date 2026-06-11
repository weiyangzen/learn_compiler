# Research: sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-populated-text-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-populated-text-section.s`
Purpose: checks that a populated normal `.text` stays ordinary executable, while `.text.foo,"axy"` gets `SHF_AARCH64_PURECODE`. Integration is execute-only section-flag propagation, with risk around contaminating regular `.text` when mixed with purecode sections.
