# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-trans.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-trans.s`

- Purpose: compares transcendental and FP64 reciprocal/sqrt timing between GFX10 and GFX11 using one shared source and dual check prefixes.
- Important symbols: FP32 `v_log_f32`, `v_rcp_f32`, `v_rsq_f32`, `v_sqrt_f32`, plus FP64 `v_rcp_f64`, `v_rsq_f64`, `v_sqrt_f64`.
- Dependencies/config: two RUN lines, one for `gfx1010` and one for `gfx1100`, both with timeline mode; `FileCheck` uses `CHECK,GFX10` and `CHECK,GFX11`.
- Integration role: explicitly encodes architectural deltas. FP32 ops stay at latency `10` in both modes, while FP64 reciprocal/rsqrt/sqrt rise from `24` on GFX10 to `40` on GFX11.
- Risks: mixed-prefix tests are compact but easy to break if output ordering changes. The file only captures a few trans ops, so it is a spot check, not full trans-pipeline coverage.
- Study notes: resource shape stays constant across generations (`HWRC` + `HWTransVALU`, with FP64 also touching `HWVALU`), so the visible difference is latency/timeline length rather than port assignment.
