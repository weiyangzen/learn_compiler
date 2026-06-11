# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte.s`
Primary positive MTE coverage file. It validates encodings and feature gating for pointer-tag generation/manipulation (`irg`, `addg`, `subg`, `gmi`, `subp/subps/cmpp`), tag-aware memory ops, MTE DC operations, and MTE sysregs/pstate (`TCO`, `GCR_EL1`, `TFSR_*`, `GMID_EL1`). This is central integration coverage for assembler, printer, and sysreg tables; study note that some instructions additionally require `mte` even when `+v8.5a` is present.
