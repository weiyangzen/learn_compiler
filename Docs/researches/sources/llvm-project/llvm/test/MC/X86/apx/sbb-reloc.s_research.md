# Research: sources/llvm-project/llvm/test/MC/X86/apx/sbb-reloc.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-reloc.s`
- Purpose: verifies relocation types for symbolic immediates in APX `sbb` object emission.
- Important symbols/config: checks `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` across byte/word/dword/qword forms, including memory destinations and APX 3-operand forms.
- Dependencies/integration: `llvm-mc -filetype=obj` feeds `llvm-readobj -r`; integration point is MC object writer relocation selection, not textual encoding.
- Risks: signed-vs-unsigned relocation choice for 64-bit immediates is easy to regress; test does not inspect addends or section offsets.
- Study notes: `sbbq $foo, ...` intentionally expects `R_X86_64_32S`, matching sign-extended imm32 encoding rules.
