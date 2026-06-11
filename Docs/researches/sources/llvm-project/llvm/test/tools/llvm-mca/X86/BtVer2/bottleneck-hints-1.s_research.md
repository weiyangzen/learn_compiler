# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-1.s`
FileCheck regression for `llvm-mca -mcpu=btver2 -bottleneck-analysis -timeline` on a 4-instruction integer add cycle. It verifies loop-carried register dependencies across `%eax/%ebx/%ecx/%edx` dominate backend pressure (`94.04%`), with no resource bottleneck; the main risk is brittleness to critical-sequence formatting and dependency-probability changes.
