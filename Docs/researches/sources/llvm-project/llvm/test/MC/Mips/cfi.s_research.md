# Research: sources/llvm-project/llvm/test/MC/Mips/cfi.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cfi.s`
Purpose: verifies MIPS register names are canonicalized to DWARF register numbers in CFI directives. Important symbols/configuration: `.cfi_register $6,$5`, `.cfi_def_cfa $fp,8`, and `.cfi_def_cfa $2,16` print as numeric forms. Integration role: ensures target register-name mapping reaches the CFI layer; risk is leaking architecture syntax into DWARF-facing assembly.
