# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-2.s`
Same read-advance idea for one-operand integer multiply: `imull (%rdi)` can start once the memory operand is available, despite implicit register operands. Risk is subtle because the instruction’s true dependencies are partly implicit, so it is easy for a model to serialize too much.
