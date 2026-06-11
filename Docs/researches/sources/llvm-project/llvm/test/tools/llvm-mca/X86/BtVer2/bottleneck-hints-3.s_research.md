# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-3.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-3.s`
Memory-copy-like load/store chain run with `-noalias=false` and bottleneck analysis. It proves the modeled bottleneck is loop-carried memory dependence plus `%xmm0` register reuse, not raw resource pressure, so it is an alias-sensitive regression for the memory-dependence engine and critical-sequence reporting.
