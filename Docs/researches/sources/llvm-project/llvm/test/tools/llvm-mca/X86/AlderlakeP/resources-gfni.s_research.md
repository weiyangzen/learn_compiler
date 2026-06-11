# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-gfni.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-gfni.s`
- Purpose/integration: validates GFNI instructions `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb` for register and memory-source forms; all register forms are 1 uOp, 5-cycle latency, 0.50 throughput, and memory forms add a load uOp with 12-cycle latency.
- Risks/study notes: the immediate-bearing affine forms and multiply form are intentionally modeled the same, so the file is guarding schedule alias reuse; if future backend work differentiates them, this test will force explicit justification.
