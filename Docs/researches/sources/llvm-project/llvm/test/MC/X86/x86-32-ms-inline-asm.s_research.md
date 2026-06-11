# Research: sources/llvm-project/llvm/test/MC/X86/x86-32-ms-inline-asm.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86-32-ms-inline-asm.s`
This test targets Intel/MS-style inline asm parsing in 32-bit mode, especially bracketed address spellings like `[ebx].0`, `[4*eax][4]`, chained displacements, and synonym forms like `pusha/pushad`, `popa/popad`, and `fwait`. It uses `llvm-mc -x86-asm-syntax=intel --output-asm-variant=0` and checks normalization into canonical AT&T-like printed forms plus encodings. Integration-wise it protects the Intel parser and pretty-printer path rather than instruction semantics. Study note: the file is mainly about address-expression folding and alias normalization, not execution behavior.
