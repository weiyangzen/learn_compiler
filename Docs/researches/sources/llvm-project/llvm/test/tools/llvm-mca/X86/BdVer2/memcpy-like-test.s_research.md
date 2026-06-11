# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/memcpy-like-test.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/memcpy-like-test.s`
Purpose: optimistic streaming copy baseline using alternating `vmovaps` loads and stores without `-noalias=false`. The file checks near-steady-state copy behavior: 800 cycles for 800 instructions, 8.0 block throughput, and moderate store wait times without the severe alias stalls seen in `load-store-alias.s`. Integration role is memcpy-like throughput modeling; study note: compare it with the alias test to isolate disambiguation effects.
