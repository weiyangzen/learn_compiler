# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependent-pmuld-paddd.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependent-pmuld-paddd.s`
Short vector-integer dependency chain: `vpmuldq` into two `vpaddd` consumers. It fixes BtVer2 latency/resource mapping across `JVIMUL`, `JVALU0`, and `JVALU1`, and the timeline shows queue growth from a tight RAW chain, so it is useful for studying vector integer pipeline balance.
