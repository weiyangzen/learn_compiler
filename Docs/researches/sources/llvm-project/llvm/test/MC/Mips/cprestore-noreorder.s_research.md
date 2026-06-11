# Research: sources/llvm-project/llvm/test/MC/Mips/cprestore-noreorder.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cprestore-noreorder.s`
Purpose: checks `.cprestore` behavior in PIC O32 and microMIPS when staying in `noreorder`. Important symbols/configuration: after each `jalr/jal` the assembler inserts `lw $gp, 8($sp)` reloads, with object output also showing `sw $gp, 8($sp)` and correct `%got/%lo` call expansion; non-PIC and N32/N64 “bad ABI” cases explicitly must not insert the reload. Integration role: core regression coverage for deferred GP reload emission; risk is duplicate reloads, missing reloads, or wrong relocation flavor in alternate ISAs.
