# Research: sources/llvm-project/llvm/test/MC/ARM/vscclrm-asm.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vscclrm-asm.s`
Purpose: exercises ARMv8.1-M Security Extension `vscclrm` register-list syntax and encoding, including `s`/`d` ranges, optional `vpr`, IT-block predication, and many invalid list shapes. Important features are `+8msecext` and optional `+mve.fp`. Study note: the register-list parser is the main target; ordering, contiguity, and mixed-class rules are heavily specified.
