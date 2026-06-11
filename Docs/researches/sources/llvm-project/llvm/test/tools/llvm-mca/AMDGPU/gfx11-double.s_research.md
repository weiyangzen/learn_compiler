# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx11-double.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx11-double.s`

- Purpose: GFX11 counterpart to the GFX10 FP64 coverage file, verifying updated latencies for the same instruction family on `gfx1100`.
- Important symbols: same opcode set as `gfx10-double.s`, preserving a one-to-one comparison surface.
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx1100 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: records the GFX11 machine model’s FP64 costs. Most instructions are latency `38`, while `v_rcp/rsq/sqrt_f64` are `40`.
- Risks: same golden-data maintenance problem as the GFX10 version, amplified by extremely long timeline expectations. Since the opcode list is mirrored, divergence between the two files must be kept intentional.
- Study notes: resource usage is unchanged from GFX10 in the visible checks; the main architectural change is much longer execution latency. This makes the pair of files useful for regression and for studying model evolution.
