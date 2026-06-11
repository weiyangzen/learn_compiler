# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-basereg.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-invalid-basereg.s`
Purpose: diagnostic test for mismatched base/index register widths in Intel address expressions. Important symbols/config: `lea rax, [rdi + edx]` expected to fail because the base is 64-bit and the index is not. Integration role: validates address-expression type checking before encoding; risk/study note: one-rule regression, clearly isolated.
