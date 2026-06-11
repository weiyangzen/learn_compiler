# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-LSU.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR7-LSU.s`
- Purpose: basic SCR7 load scheduling regression.
- Important symbols/config: four `lw` instructions, checked against `Dispatch Width: 2`, latency `3`, and LSU-only resource usage.
- Dependencies/integration: depends on `SCR7_LSU` and on `llvm-mca` correctly reporting loads with `MayLoad`.
- Risks/study notes: this is intentionally minimal: no dependencies between loads, no stores, no address-generation variation. It confirms the baseline LSU contract but will not expose load-use bypass or memory-ordering behavior.
