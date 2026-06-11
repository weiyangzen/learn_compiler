# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_err.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_err.s`
- Purpose: cross-generation negative coverage for AMDGPU assembler acceptance rules, mostly “instruction not supported on this GPU” plus a few GFX10-only operand-form errors.
- Important symbols/config: multiple `RUN:` lines over `gfx601`, `gfx701`, `gfx801`, `gfx900`, `gfx1010` with check-prefix matrices like `GFX6-7`, `GFX6-8`, `GFX6-9`, `GFX8-9`, `GFX10`; organized by encoding families `ENC_DS`, `ENC_SOP1`, `ENC_SOP2`, `ENC_SOPC`, `ENC_SOPK`, `ENC_SOPP`, `DPP8`, `VOP2`.
- Dependencies: instruction feature tables in the AMDGPU backend, operand validators, FileCheck prefix selection to express per-architecture expectations in one file.
- Integration role: acts as a regression fence for ISA feature gating across generations, especially where the same mnemonic exists only on later GPUs or changes operand legality on GFX10.
- Risks: dense multi-prefix expectations are easy to desynchronize from backend feature tables; a single instruction change can require edits in several prefixes; some tests combine “unsupported” and “invalid operand” semantics, which can be sensitive to matcher ordering.
- Study notes: useful examples are `v_fmaak_f32`/`v_fmamk_f32`, which are unsupported pre-GFX10 but additionally enforce the GFX10 “only one unique literal operand” rule, and `v_add_co_ci_u32`, which shows architecture-dependent rejection reasons.
