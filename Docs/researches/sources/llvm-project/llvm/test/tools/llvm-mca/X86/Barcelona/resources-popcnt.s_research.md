# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-popcnt.s

Source group: `group-007088-40cc4a2f3ef7`
Grouped report: `Docs/researches/groups/group-007088-40cc4a2f3ef7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-popcnt.s`
- Purpose: focused coverage for `popcntw/popcntl/popcntq`, with register and memory-source variants across 16/32/64-bit widths.
- Important configuration: same `llvm-mca`/`FileCheck` scaffold as the other Barcelona resource tests, using the x86_64 triple and `-mcpu=x86-64`.
- Dependencies and integration role: verifies that register forms stay single-uOp/port-1 operations while memory forms split into compute plus load pressure on `SBPort23`; this is a narrow scheduler regression test for POPCNT width handling.
- Risks and study notes: small files like this are sensitive to seemingly minor model changes because every checked number matters; the useful comparison is register vs memory form, not width, since all widths are expected to share the same profile here.
