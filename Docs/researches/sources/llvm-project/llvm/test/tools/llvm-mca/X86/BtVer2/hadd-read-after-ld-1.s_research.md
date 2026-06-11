# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-1.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-1.s`
Two-instruction test for `vhaddps (%rdi), %xmm1, %xmm2` after a `vshufps` producer. The important configuration is `-resource-pressure=false -timeline`; it pins the folded-load latency at 9 cycles and studies read-after-load scheduling for the XMM form.
