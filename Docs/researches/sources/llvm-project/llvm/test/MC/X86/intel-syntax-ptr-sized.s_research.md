# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-ptr-sized.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-ptr-sized.s`
Purpose: verify unsized Intel memory operands default to pointer-sized forms for branch/stack/system instructions, with mode dependence. Important symbols/config: `push/call/pop/jmp [eax]`, `lgdt/lidt/sgdt/sidt [eax]`, then `.code16` equivalents changing from `l` to `w` forms. Integration role: tests instruction-specific size inference policy in the Intel parser; risk/study note: complements the ambiguity test by documenting the intentional exceptions.
