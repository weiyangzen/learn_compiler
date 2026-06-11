# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-none.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-none.s`
Minimal summary-view test for one `add %eax, %ebx` with `-iterations 1 -bottleneck-analysis`. Its role is negative coverage: it requires the “No resource or data dependency bottlenecks discovered” message and implicitly rejects any backend-pressure section, so output wording changes are the main fragility.
