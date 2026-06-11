# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/clear-super-register-1.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/clear-super-register-1.s`
This Barcelona test checks super-register clearing: `lzcntl %ecx, %eax` kills the prior `RAX` definition from `imulq` and clears the upper half, so `andq %rcx, %rax` need only wait on `lzcnt`, not the earlier `imul`. Dependencies are the Barcelona rename/dependency model and timeline view; risk is subtle alias semantics between `eax` and `rax`.
