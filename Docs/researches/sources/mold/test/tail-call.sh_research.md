# Research: sources/mold/test/tail-call.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tail-call.sh`
Purpose: runtime smoke test for optimized tail-call sequences across linked objects, with an extra RISC-V disassembly check. Important symbols/config: `add2()` tail-calls `add1()`, main prints `42`; on RISC-V objdump should contain compressed jump `bfed`. Dependencies/integration: linker must preserve/relax branch forms correctly. Risks/study notes: architecture-specific codegen expectation is narrow.
