# Research: sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-text-section-data.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/execute-only-text-section-data.s`
Purpose: checks that putting data in normal `.text` does not mark it purecode, while `.text.foo,"axy"` still does. Integration is section-local flagging policy, with study note that purecode is opt-in per section, not inferred from name.
