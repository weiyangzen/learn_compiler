# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-straddles-region.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-straddles-region.s`
- Purpose: confirms SEW/LMUL instruments inside a region do not affect trailing code outside the region.
- Important symbols/config: same region body as previous file, followed by another `vdiv.vv` outside region that is intentionally ignored by checked output.
- Dependencies/integration: region isolation in parser and report generator.
- Risks/study notes: identical structure to LMUL straddle test; together they verify both instrument kinds obey region bounds.
