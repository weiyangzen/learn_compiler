# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-4xx.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-4xx.s`
Large encoding test for PowerPC 4xx-specific instructions, including DCR access, TLB read/write aliases, cache-control ops, SPR moves, and branch-register family instructions. It mainly protects alias parsing (`tlbre`, `tlbwe`, `dci`, `ici`) and embedded-core opcode emission.
