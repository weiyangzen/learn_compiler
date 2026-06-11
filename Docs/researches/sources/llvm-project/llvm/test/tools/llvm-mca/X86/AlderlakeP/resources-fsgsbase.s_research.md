# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fsgsbase.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fsgsbase.s`
- Purpose/integration: checks `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32/64-bit forms, all marked `MayLoad`, `MayStore`, and `HasSideEffects`, with 1 uOp, extremely high 100-cycle latency, and low 0.25 throughput.
- Risks/study notes: these numbers are clearly modeling privileged/special-register access cost rather than ordinary ALU behavior; the test’s main sensitivity is side-effect and special-resource classification, not per-width differentiation, since every form is intentionally identical.
