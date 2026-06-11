# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lzcnt.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lzcnt.s`
- Purpose/integration: small test for `lzcntw/l/q` with register and memory-source operands; all register forms are 1 uOp, 3-cycle latency, 1.00 throughput, and memory forms add a load uOp and 8-cycle latency.
- Risks/study notes: it mirrors `popcnt` and `tzcnt` style checks, so unexpected divergence across these count instructions usually means schedule-table inconsistency; the resource model is simple and centered on `ADLPPort01` plus standard load ports.
