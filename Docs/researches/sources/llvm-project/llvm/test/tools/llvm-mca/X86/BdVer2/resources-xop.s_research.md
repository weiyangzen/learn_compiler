# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-xop.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-xop.s`
- Purpose: instruction-table regression test for BdVer2 XOP instructions, spanning `vfrcz*`, `vpcmov`, `vpcom*`, `vpermil2*`, horizontal add/sub families, MAC variants, rotates/shifts, and `vpperm`.
- Important configuration: same `llvm-mca ... -instruction-tables` pattern; checks compare normalized mnemonics, including immediate-decoded aliases like `vpcomb $0` becoming `vpcomltb`.
- Important symbols/data: the file stresses both register and memory forms, plus XMM/YMM width variants; the CHECK data records widened YMM cost growth, memory-form uop inflation, and which resource groups each family uses (`PdFPU1/2`, `PdFPMAL`, `PdFPMMA`, `PdLoad`).
- Dependencies/integration: validates BdVer2’s XOP scheduling model and the assembler/disassembler canonical form used by `llvm-mca`; resource-pressure summaries catch backend port/buffer mapping regressions beyond simple latency changes.
- Risks/study notes: this is dense but patterned; compare register vs memory forms and XMM vs YMM forms to learn the model. Alias rewrites are a fragile point: test failures may reflect printer changes, not scheduler changes.
