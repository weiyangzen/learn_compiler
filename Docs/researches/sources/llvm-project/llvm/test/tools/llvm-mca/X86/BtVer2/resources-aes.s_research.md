# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-aes.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-aes.s`
Instruction-table test for AES ops (`aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, `aeskeygenassist`) in register and memory forms under `-instruction-tables`. It anchors BtVer2 uOp counts, latencies, throughput, and per-resource usage for AES instructions; the biggest risk is target-model churn because every resource number is explicitly pinned.
