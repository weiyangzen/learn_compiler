# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-3.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-3.s`
Purpose: adds a real integer producer (`addl %eax,%eax`) ahead of two `vpinsrb` consumers. The key checks show the inserts keep their 2-uop, 12-cycle character and accumulate long scheduler waits, validating forwarding with an actual producer chain instead of isolated op latency. Integration role is producer-consumer forwarding regression; risk is sensitivity to both integer EX timing and vector insert modeling.
