# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-pclmul.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-pclmul.s`
- Purpose/integration: two-case test for `pclmulqdq` register and memory-source forms, asserting 1 uOp / 3-cycle / 1.00 throughput for register input and an added load uOp plus 10-cycle latency for memory input, with compute pressure isolated to `ADLPPort05`.
- Risks/study notes: the fixed immediate `$11` is only here to exercise encoding; the main contract is that carry-less multiply is modeled as a dedicated port-5 vector integer op, so backend resource reclassification would show up immediately.
