# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_PIC-small-relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_PIC-small-relocations.s`
Purpose: tiny FreeBSD/x86_64 test for a small-model PC-relative call relocation. Important symbols are `foo`, `main`, and label `insn1`, where `callq foo` is checked via `decode_operand(insn1, 0) = foo - next_pc(insn1)`. Dependencies/integration: `llvm-mc` emits the object and `llvm-rtdyld -check` validates relocation encoding. Risks/study notes: intentionally narrow scope; useful as the simplest branch-relocation sanity check.
