# Research: sources/llvm-project/llvm/test/MC/X86/apx/ccmp-reloc.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-reloc.s`
- Purpose: relocation test for symbolic immediates in APX `ccmpb*` forms.
- Important details: emits ELF object relocations for byte/word/dword/qword CCMP immediate operands to both register and memory targets, checking `R_X86_64_8/16/32/32S`.
- Integration/risk/study notes: this ties CCMP immediate encoding to ELF relocation selection; especially important because CCMP has many opcode families but relocation width must still follow operand size rules.
