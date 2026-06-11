# Research: sources/llvm-project/llvm/test/MC/PowerPC/htm.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/htm.s`
Positive encoding test for hardware transactional memory instructions (`tbegin`, `tend`, `tabort*`, `tsuspend`/`tresume`, `tcheck`, `treclaim`, `trechkpt`). It covers aliases like `tsr. 0/1` and checks both endiannesses; risk is mnemonic alias parsing versus raw opcode selection.
