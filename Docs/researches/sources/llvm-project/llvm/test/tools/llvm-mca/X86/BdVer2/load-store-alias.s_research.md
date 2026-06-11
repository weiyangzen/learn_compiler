# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-store-alias.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/load-store-alias.s`
Purpose: stress copy-like load/store pairs under `-noalias=false`, forcing conservative alias assumptions. Compared with the optimistic copy test, total cycles jump to 2403 and store-side waits dominate, while the same `vmovaps` instructions retain their basic latency/throughput specs. Integration role is memory-disambiguation regression coverage; study note: this file pairs directly with `memcpy-like-test.s` to show alias-policy impact.
