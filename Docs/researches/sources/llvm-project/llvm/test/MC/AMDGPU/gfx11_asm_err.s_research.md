# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_err.s

Source group: `group-006764-d896ef9cbf57`
Grouped report: `Docs/researches/groups/group-006764-d896ef9cbf57_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_err.s`
- Purpose: broad negative assembler test for GFX11-specific diagnostics across SALU, LDS-direct, DPP, atomics, memory offsets, unsupported instructions, and structured immediates.
- Configuration: negative `llvm-mc -triple=amdgcn -mcpu=gfx1100 -filetype=null` run with `GFX11` error checks.
- Important symbols/patterns: malformed `s_delay_alu`; invalid `wait_vdst`/`wait_exp`; unsupported mnemonics like `s_wait_alu`, `v_dot4c_i32_i8`, `s_load_b96`, `s_buffer_load_b96`; DPP operand legality on `v_add3_*`, `v_fmac_*`, `v_fma_mix*`, `v_cmp*_dpp`; memory offset range checks on `scratch_store_b128` and `flat_atomic_add_f32`; `s_wait_event` structured immediate validation.
- Dependencies/integration: hits many parser subsystems at once: opcode support tables, custom operand parsers, modifier ranges, immediate width checks, DPP form restrictions, and diagnostic messages.
- Risks covered: especially valuable for preventing “accept then misencode” bugs. It also guards GPU-generation naming boundaries, e.g. rejecting GFX12 `s_wait_alu` on GFX11 even though semantics are related.
- Study notes: this file is best read as a catalog of parser invariants. Many tests are not about syntax alone; they encode semantic constraints such as which source operands may be SGPRs or literals in DPP forms.
