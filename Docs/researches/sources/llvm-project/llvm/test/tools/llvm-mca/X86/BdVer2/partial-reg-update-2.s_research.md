# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-2.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/partial-reg-update-2.s`
Purpose: width-mixing hazard test: `imulq %rax,%rbx`, `lzcntw %ax,%bx`, then `addl %ecx,%ebx`. The file checks that 16-bit and 32-bit consumers serialize behind the earlier wide producer, with `lzcntw` modeled as 2 uOps and timeline waits concentrated after `imulq`. Integration role is partial-register false-dependency coverage; risk is strong dependence on `%ax/%bx/%ebx` merge semantics.
