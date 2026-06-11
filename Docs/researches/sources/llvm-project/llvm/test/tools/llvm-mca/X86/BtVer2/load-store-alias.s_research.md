# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/load-store-alias.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/load-store-alias.s`
Same 8-op load/store pattern as the memcpy-like tests, but explicitly run with `-noalias=false`. The file isolates the aliasing case and expects strong serialization in the timeline and wait stats, so it is the non-bottleneck-analysis counterpart to `bottleneck-hints-3.s`.
