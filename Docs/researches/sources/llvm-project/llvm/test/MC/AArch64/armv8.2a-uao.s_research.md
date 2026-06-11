# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-uao.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-uao.s`
- Purpose: tests UAO pstate/system-register access and immediate validation.
- Important symbols/configuration: accepted under `+v8.2a` and `+v8r`; checks `msr uao, #0/#1`, `msr uao, x1`, `mrs x2, uao`; rejects immediate `#16`.
- Dependencies: pstate immediate `[0,15]` validation and system-register exposure for `UAO`.
- Integration role: parallel to PAN testing, confirming both immediate and register forms are wired for this state bit.
- Risks: limited negative coverage; wrong-register-class cases are not tested here.
- Study notes: UAO behaves similarly to PAN in the assembler surface.
