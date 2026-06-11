# Research: sources/llvm-project/llvm/test/MC/X86/pltoff.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/pltoff.s`
Purpose: tests ELF `@PLTOFF` relocation assembly, object relocation kind `R_X86_64_PLTOFF64`, and size validation errors on narrower destinations. Important symbols: `puts@PLTOFF`, `.text@PLTOFF`, and the negative `movl` case behind `--defsym ERR=1`. Integration role: relocation-expression parsing and size checking; risk is wrong relocation kind or missing width diagnostics.
