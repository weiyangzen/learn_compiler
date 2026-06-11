# Research: sources/llvm-project/llvm/test/MC/X86/apx/add-reloc.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/add-reloc.s`
- Purpose: relocation test for APX `add` with symbolic immediates; verifies the object writer chooses relocation width from operand size, not from APX decorators or three-operand form.
- Important details: `llvm-mc -filetype=obj | llvm-readobj -r` feeds `FileCheck`; cases cover `{evex}`, `{nf}`, register destinations, memory destinations, and 8/16/32/64-bit forms mapping to `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`, and signed `R_X86_64_32S`.
- Integration/risk/study notes: this sits at the MC/ELF relocation boundary, not just parser/encoder coverage; the key edge is `addq $foo` still using a 32-bit signed relocation, and APX syntax variants must not perturb that.
