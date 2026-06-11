# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-rdrand.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-rdrand.s`
Covers `rdrand` in 16/32/64-bit forms, all marked side-effecting with 25 uOps and extremely high latency, especially `rdrandw` (`1386`). The dependency is the Sapphire Rapids random-instruction model, and the integration role is catching accidental “normalization” of these exceptional instructions into ordinary ALU-like entries. Study note: throughput is fixed at `7.00` across widths despite latency differences.
