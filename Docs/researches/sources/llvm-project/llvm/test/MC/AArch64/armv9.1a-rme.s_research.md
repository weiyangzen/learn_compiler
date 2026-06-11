# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.1a-rme.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.1a-rme.s`
Mixed positive/negative coverage for RME-related sysregs (`GPCCR_EL3`, `GPTBR_EL3`) and TLB/DC ops (`rpaos`, `rpalos`, `paallos`, `paall`, `cigdpapa`, `cipapa`), while also showing `MFAR_EL3` is already accepted without `+rme`. Integration-wise this is a nuanced feature-boundary test: some names are pure RME, some are preexisting aliases that must remain available.
