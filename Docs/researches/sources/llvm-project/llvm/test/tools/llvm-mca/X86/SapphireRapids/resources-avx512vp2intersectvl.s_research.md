# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vp2intersectvl.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vp2intersectvl.s`
Tiger Lake-based llvm-mca coverage for AVX-512VL `vp2intersectd/q` XMM/YMM forms, including broadcasts and separate latency differences between XMM memory forms (`7`) and YMM memory forms (`8`). Integration role is checking both instruction-table accounting and port split across `ICXPort0/1` plus load ports `2/3`. Study note: unlike many other vector tests, these forms explicitly show width-sensitive memory latency.
