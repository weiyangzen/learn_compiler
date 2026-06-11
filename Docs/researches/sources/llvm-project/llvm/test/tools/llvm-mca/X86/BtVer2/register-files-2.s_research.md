# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-2.s`
Same code as `register-files-1.s`, but with `-register-file-size=5`. The purpose is to surface RAT stalls from FP register scarcity while keeping the same instruction mix, so it ties dispatch-stall accounting directly to configurable PRF size.
