# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-mwaitx.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-mwaitx.s`
Purpose: validates AMD `monitorx` and `mwaitx`. Important metadata: both are modeled as `1 uOp / 100 cyc / 0.33 RT` with side effects and balanced SBPort0/1/5 pressure, but no explicit load/store flags in the check table. Integration role: ensures wait/monitor instructions remain represented as heavyweight special operations in llvm-mca. Risk: real hardware semantics are deeper than this simple model, so this test should be read as scheduler metadata validation only.
