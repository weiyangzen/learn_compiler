# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/independent-load-stores.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/independent-load-stores.s`
Ten independent memory RMW `addq $44, offset(%r14)` instructions are run both with default alias assumptions and with `-noalias=false`. This file’s integration role is to prove alias settings radically change throughput and queueing (about `1008` vs `6003` cycles), so it is a high-value regression for memory-disambiguation policy.
