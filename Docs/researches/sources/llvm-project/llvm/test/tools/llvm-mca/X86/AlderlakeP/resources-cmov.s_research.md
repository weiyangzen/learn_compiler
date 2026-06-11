# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmov.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmov.s`
- Purpose/integration: exhaustive condition-matrix coverage for `cmovcc` in 16/32/64-bit forms with register and memory sources; all register forms are modeled as 1 uOp, 1-cycle latency, 0.50 throughput, while all memory forms become 2 uOps / 7-cycle latency with standard load-port additions.
- Risks/study notes: the main value is breadth rather than opcode complexity, ensuring every condition-code alias prints and schedules identically; if a single `cmovcc` variant diverges, it usually points to instruction-definition coverage gaps or printer inconsistencies, not execution-model nuance.
