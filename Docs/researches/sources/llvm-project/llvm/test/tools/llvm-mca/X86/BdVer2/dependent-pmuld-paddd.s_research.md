# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependent-pmuld-paddd.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/dependent-pmuld-paddd.s`
Purpose: latency-bound vector chain `vpmuldq -> vpaddd -> vpaddd` for dependent integer SIMD ops. Key checks are the strict 4/2/2 latencies, 0.50 IPC, and per-instruction resource placement across BdVer2 vector units. Integration role is baseline dependency-chain validation; risk is that any change in vector op decomposition or latency tables will shift the long timeline.
