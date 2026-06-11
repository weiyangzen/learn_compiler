# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-1.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/clear-super-register-1.s`
- Purpose: checks that a 32-bit defining instruction (`lzcnt %ecx, %eax`) kills the prior 64-bit `%rax` definition, allowing later consumers to depend on the cleared super-register state instead of the older `imulq`.
- Important configuration: `-resource-pressure=false -timeline -timeline-max-iterations=2 -iterations=100`; comments explicitly state the intended partial/super-register semantics.
- Important symbols/data: `imulq $5, %rcx, %rax` is the long-latency producer; `lzcntl %ecx, %eax` redefines the low 32 bits and clears the upper 32 bits; `and %rcx,%rax` should become ready from `lzcnt`, not from `imulq`; `bsf %rax,%rcx` then depends on the `and`.
- Dependencies/integration: this is a rename/data-dependency regression for `llvm-mca`’s register-dependence tracking on x86 partial-register semantics for BdVer2.
- Risks: easy to regress if super-register clearing is modeled only in register allocation but not in dependency analysis. The timeline is the key proof; if it shifts, the core intended property is gone even if uOp counts remain unchanged.
- Study notes: the comments are the whole thesis of the test. Read the timeline specifically to confirm `andq` issues after `lzcntl`, not after the earlier `imulq`.
