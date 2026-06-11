# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx12-pseudo-scalar-trans.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx12-pseudo-scalar-trans.s`

- Purpose: timing/resource test for GFX12 pseudo-scalar transcendental instructions encoded as `v_s_*` ops.
- Important symbols: `v_s_exp/log/rcp/rsq/sqrt_f32` and `v_s_exp/log/rcp/rsq/sqrt_f16`, all operating on scalar registers (`s0`…`s5`).
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx1200 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: verifies that these pseudo-scalar trans ops are accepted by the backend and modeled like RC/transcendental operations despite scalar operands.
- Risks: unusual instruction family, so parser/printer changes could be fragile. The file only covers timing; it does not prove any correctness relationship between scalar and vector encodings.
- Study notes: every op is `1 uOp`, latency `8`, and consumes both `HWRC` and `HWVALU`, with no separate scalar-unit pressure. The timeline shows a mostly serialized chain because many instructions reuse earlier scalar results.
