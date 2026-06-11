# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-double.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx10-double.s`

- Purpose: broad `gfx1010` coverage for FP64 conversion, math, compare, divide-helper, and transcendental-like instructions.
- Important symbols: conversions (`v_cvt_*_f64`), decomposition ops (`v_frexp_*`, `v_fract_f64`), rounding ops, FP64 arithmetic (`v_fma_f64`, `v_add_f64`, `v_mul_f64`, `v_min/max_f64`), division helpers (`v_div_fmas_f64`, `v_div_fixup_f64`, `v_div_scale_f64`), `v_ldexp_f64`, `v_trig_preop_f64`, compares, and `v_rcp/rsq/sqrt_f64`.
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx1010 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: acts as a golden latency/resource table for much of the FP64 VALU/TransVALU surface on GFX10. Most instructions are modeled with latency `22`; reciprocal/sqrt family is `24`.
- Risks: large golden table with exact textual spellings and long timelines, so backend printer/model churn can cause noisy failures. It does not compare against another architecture in-file, so cross-generation drift must be inferred elsewhere.
- Study notes: nearly every instruction consumes both `HWRC` and `HWVALU`; only `v_rcp/rsq/sqrt_f64` additionally hit `HWTransVALU`, and `v_div_scale_f64` also consumes `HWSALU`. This file pairs naturally with `gfx11-double.s` to study generation-to-generation latency inflation.
