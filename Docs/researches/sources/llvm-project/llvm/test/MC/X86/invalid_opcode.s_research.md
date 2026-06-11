# Research: sources/llvm-project/llvm/test/MC/X86/invalid_opcode.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/invalid_opcode.s`
Purpose: verifies that raw opcode bytes `.word 0xffff` survive object emission/disassembly and are printed as `<unknown>`. Important config is the `llvm-mc -filetype=obj | llvm-objdump -d` pipeline on `x86_64`. Integration role: a minimal disassembler fallback test; risk is accidental decoding of invalid encodings or changed `<unknown>` formatting.
