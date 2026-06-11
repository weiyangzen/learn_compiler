# Research: sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-populated-text-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ARM/execute-only-populated-text-section.s`
Purpose: ARM ELF counterpart of the AArch64 purecode-population test, expecting `SHF_ARM_PURECODE` only on `.text.foo,"axy"`. Integration and risk are identical but target-specific.
