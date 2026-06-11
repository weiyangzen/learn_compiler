# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx942_asm_features.s

Source group: `group-006886-4f3cd11fd65a`
Grouped report: `Docs/researches/groups/group-006886-4f3cd11fd65a_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx942_asm_features.s`
- Purpose: positive feature/encoding test for `llvm-mc` on `amdgcn` `-mcpu=gfx942`, with cross-checks that many operands/opcodes are rejected on `gfx90a`/`gfx1010` and still accepted on `gfx950`.
- Important configuration: `RUN` lines use `-show-encoding` plus `FileCheck --strict-whitespace`; negative runs use `not llvm-mc ... -filetype=null` and distinguish `invalid operand` from `instruction not supported`.
- Important symbols/features covered: new cache/streaming modifiers (`sc0`, `sc1`, `nt`, `nosc0`, `nosc1`, `nont`), `buffer_wbl2`/`buffer_inv`, new/expanded atomic forms (`flat_*`, `global_*`, `buffer_*`, `ds_*`), LDS-loading global/scratch ops, new `s_getreg_b32 hwreg(...)` IDs, `v_mov_b64`, `v_lshl_add_u64`, `v_fmac_f64_{e32,e64}`, `v_fmamk_f32`, `v_fmaak_f32`, and many `bf8`/`fp8` conversion opcodes.
- Dependencies: LLVM MC AMDGPU parser/encoder, operand validation, hardware-register tables, literal/immediate encodings, DPP/SDWA/E64 modifier handling, and FileCheck’s line-relative diagnostics.
- Integration role: this is a contract test for assembler feature gating and exact binary encodings on gfx942-class hardware; it also documents which gfx942 additions propagate to gfx950.
- Risks: very dense coverage means failures can be noisy; some negative checks only assert `error:` without pinning the exact message, so diagnostic wording/precision regressions can slip through. The file also mixes parser validation, feature gating, and encoding checks, so root-cause triage may be slow.
- Study notes: track recurring categories rather than individual lines: cache modifiers on memory ops, new atomic return/non-return forms, LDS-from-global/scratch loads, hardware register exposure, 64-bit vector move/ALU forms, and bf8/fp8 conversion syntax variants (`e32`, `e64`, `sdwa`, `dpp`, `op_sel`, `clamp`, `mul/div`).
