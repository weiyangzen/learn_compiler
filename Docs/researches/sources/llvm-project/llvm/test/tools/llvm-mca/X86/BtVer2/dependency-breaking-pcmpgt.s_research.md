# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpgt.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpgt.s`
Similar structure to the previous file, but `vpcmpgt*` self-compares are modeled as zero idioms removed by the renamer. The key symbols are zero latency, zero resource pressure, and `DR`-only timeline entries, making this a strong regression for zero-idiom recognition.
