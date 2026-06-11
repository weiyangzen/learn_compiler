# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-popcnt.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-popcnt.s`
- Purpose/integration: checks `popcntw/l/q` register and memory forms; all register variants are 1 uOp, 3-cycle latency, 1.00 throughput, and memory-source forms add one load uOp with 8-cycle latency.
- Risks/study notes: the file intentionally matches the structural pattern of `lzcnt`; if one changes without the other after scheduler edits, that asymmetry deserves scrutiny because both are modeled as simple count ops on `ADLPPort01`.
