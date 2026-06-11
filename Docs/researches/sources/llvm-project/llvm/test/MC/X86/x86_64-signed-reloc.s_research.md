# Research: sources/llvm-project/llvm/test/MC/X86/x86_64-signed-reloc.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_64-signed-reloc.s`
This file validates relocation kinds chosen for immediate operands in x86_64 ELF, distinguishing signed 32-bit relocations (`R_X86_64_32S`) from unsigned (`R_X86_64_32`). It uses several instructions (`pushq`, `addq`, `andq`, `movq`, `bextr`, `imul`) to show that operand width and opcode semantics influence relocation selection. Integration role: assembler/object-writer ABI correctness, not parser correctness. Study note: `bextr` is the interesting contrast case, because the 32-bit form uses `R_X86_64_32` while 64-bit forms use `R_X86_64_32S`.
