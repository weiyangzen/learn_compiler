# Research: sources/llvm-project/llvm/test/MC/Mips/cpadd.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cpadd.s`
Purpose: checks `.cpadd` printing and lowering behavior in PIC vs non-PIC modes. Important symbols/configuration: `.cpadd $4` stays visible in asm output; in PIC objects it expands to `addu/daddu $4,$4,$gp`, while non-PIC object output must not contain that synthesized instruction. Integration role: validates directive expansion is conditional on relocation mode and ABI width; risk is unconditional expansion or wrong 32/64-bit opcode choice.
