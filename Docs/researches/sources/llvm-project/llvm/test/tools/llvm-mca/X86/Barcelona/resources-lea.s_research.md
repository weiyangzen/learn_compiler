# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-lea.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-lea.s`
Combinatorial sweep of `lea` addressing modes, widths, base/index/scale choices, and displacement sizes. The key assertion is uniformity: every variant stays 1 uOp, 1-cycle latency, 0.5 throughput with symmetric Port0/1 pressure, so the test primarily guards against address-form-specific modeling regressions.
