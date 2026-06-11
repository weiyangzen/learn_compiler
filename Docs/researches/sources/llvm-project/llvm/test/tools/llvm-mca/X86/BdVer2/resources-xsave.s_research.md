# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-xsave.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-xsave.s`
- Purpose: tiny instruction-table test for XSAVE-family/system-state instructions on BdVer2.
- Important configuration: `xgetbv`, `xrstor`, `xrstors`, `xsave`, `xsetbv` under `-instruction-tables`; all are checked as single-uop, high-latency/side-effecting operations, with load/store flags on memory forms.
- Important symbols/data: resource pressure is intentionally trivial: every instruction maps only to `PdEX0/PdEX1` halves in the summary.
- Dependencies/integration: exercises special/system instruction modeling in `llvm-mca`, not general arithmetic scheduling.
- Risks/study notes: because the modeled values are coarse (`100` latency, `0.50` throughput for all), this file mostly guards classification and resource attachment, not nuanced performance realism.
