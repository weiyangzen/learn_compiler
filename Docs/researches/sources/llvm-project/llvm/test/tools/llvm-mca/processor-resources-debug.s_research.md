# Research: sources/llvm-project/llvm/test/tools/llvm-mca/processor-resources-debug.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/processor-resources-debug.s`
Purpose: complementary debug test that full simulation prints detailed processor resources with buffer sizes. Important symbols/configuration: same Apple M1 single-`add` region, but plain `-debug` instead of `-instruction-tables`; checks `BufferSize=` annotations and absence of mask-only output. Dependencies/integration: exercises the simulated debug dump rather than the instruction-table-only mode. Risks/study notes: tightly coupled to resource inventory and buffer sizing in the M1 scheduling model.
