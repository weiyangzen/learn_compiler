# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-1.s`
Tests super-register clearing after `imulq $5, %rcx, %rax` is followed by `lzcnt %ecx, %eax`. The core point is that the 32-bit `lzcnt` kills the prior full `RAX` definition, allowing `and %rcx, %rax` to wait only on `lzcnt` and not the older `imul`; this guards rename/dependency modeling for upper-half clearing.
