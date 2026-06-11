# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-add-sequence.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-add-sequence.s`

- Purpose: dependency-chain timing test for three `v_add_f32` instructions on `gfx1010`.
- Important symbols: two independent adds into `v0` and `v1`, then a dependent add `v2, v1, v0`.
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx1010 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: validates that `llvm-mca` respects source dependencies and does not schedule the third add until both producer results are available.
- Risks: very small test; it only checks one ALU op and one simple dependency pattern.
- Study notes: each add is `1 uOp`, latency `5`, and uses both `HWRC` and `HWVALU`. The timeline shows the third add delayed until the first two complete, which is the whole point of the file.
