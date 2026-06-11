# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_wmma_w32.s

Source group: `group-006853-69f6e2115e53`
Grouped report: `Docs/researches/groups/group-006853-69f6e2115e53_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_wmma_w32.s`
- Purpose: mixed positive/negative MC test for GFX12 WMMA/SWMMA W32 instructions. It validates both encodings and operand/modifier rejection rules.
- Important symbols/configuration: two `RUN` lines.
  - `not llvm-mc ... -show-encoding` with `FileCheck --check-prefix=GFX12` captures successful encodings embedded in a file that also contains failing lines.
  - `not llvm-mc ... -filetype=null 2>&1 | FileCheck --check-prefix=GFX12-ERR --implicit-check-not=error:` checks diagnostics.
- Instruction families covered:
  - `v_wmma_*` for f16/bf16/fp8/bf8/integer WMMA forms,
  - `v_swmmac_*` for sparse WMMA accumulate forms,
  - shape/type variants such as `16x16x16`, `16x16x32`, `16x16x64`, `f16`, `bf16`, `iu8`, `iu4`, `fp8`, `bf8`.
- Behavioral rules captured:
  - which instructions allow `clamp` and which reject it,
  - valid/invalid `neg_lo`, `neg_hi`, `op_sel`, `op_sel_hi`, and `index_key`,
  - strict operand class requirements for VGPR tuples versus SGPRs/literals,
  - accumulator operand exceptions where immediates like `1` or `1.0` are accepted for some `v_wmma_*` forms but not for `v_swmmac_*`.
- Dependencies/integration role: locks assembler-side semantic validation for matrix instructions whose operand grouping and modifier legality are nontrivial and type-dependent.
- Risks: dense matrix of near-duplicate cases is fragile and easy to desynchronize from backend validation logic; the same diagnostic text is relied on across many type variants.
- Study notes: this file reads like a legality table. Compare rows across datatypes to see which modifier permissions come from instruction class versus numeric format.
