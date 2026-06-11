# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/zero-idioms-avx-256.s

Source group: `group-007095-c2d6ab003854`
Grouped report: `Docs/researches/groups/group-007095-c2d6ab003854_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/zero-idioms-avx-256.s`
- Purpose: targeted AVX-256 zero-idiom regressions plus one negative/control case (`vperm2f128` chain).
- Important configuration: multiple `LLVM-MCA-BEGIN/END` regions with labels; `-timeline -timeline-max-iterations=3`.
- Important symbols/data: regions 1 and 2 test `vxorps/vxorpd` zeroing feeding `vblend*`; regions 3 and 4 test `vandnps %ymm2,%ymm2,%ymm3` as a zero idiom; region 5 shows `vperm2f128` is not a cheap zero idiom and has heavy uop/resource cost. The file includes a visible TODO noting incorrect resource usage for 256-bit XOR zero idioms.
- Dependencies/integration: guards both dependency-breaking behavior and backend resource modeling for AVX 256-bit idioms on BdVer2.
- Risks/study notes: the TODO is the main caveat: current checks intentionally encode a known modeling bug, so future “fixes” should update the test rather than treat failures as regressions automatically.
