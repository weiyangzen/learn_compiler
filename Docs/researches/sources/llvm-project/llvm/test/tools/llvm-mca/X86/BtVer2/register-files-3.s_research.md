# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-3.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-3.s`
`idiv %eax` repeated twice under `-register-file-size=5`. It fixes long integer-divide latency/throughput, integer PRF mapping counts, and the expected RAT stall share from a small PRF; this is more about rename capacity than execution-unit contention.
