# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-4.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-4.s`
Purpose: stress outstanding integer mappings with 22 iterations of `idivl %eax` at default PRF size. The file checks no RAT stalls but very high live mapping accumulation (66 max used) because long-latency divides retain renamed state for many iterations. Integration role is “ample PRF but deep live range” coverage; risk is sensitivity to retirement timing and outstanding-window limits.
