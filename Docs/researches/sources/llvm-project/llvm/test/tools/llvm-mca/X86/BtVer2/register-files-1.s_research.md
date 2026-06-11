# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-1.s`
Two dependent FP ops (`vaddps`, `vmulps`) with `-dispatch-stats -register-file-stats`. This is the baseline PRF test: no dispatch stalls, 10 FP mappings, and ordinary queue growth from dependence; it is the control case for the next files.
