# Research: sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/tzcnt-intel.s`
- Purpose: Intel-syntax companion for APX `tzcnt`.
- Important symbols/config: same w/l/q reg-reg and memory-reg coverage, with memory rendered as typed Intel pointers.
- Dependencies/integration: Intel parser/printer verification layered on the same MC opcode checks.
- Risks: limited addressing/operand matrix means it is a smoke test, not exhaustive APX BMI coverage.
- Study notes: notable because memory displacement here is `123`, while some surrounding files use `291`; that shows the exact address pattern is incidental.
