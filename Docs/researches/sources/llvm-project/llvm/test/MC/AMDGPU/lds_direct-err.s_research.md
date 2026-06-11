# Research: sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-err.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/lds_direct-err.s`
Negative MC test for `lds_direct` on `gfx900`. It exercises assembler diagnostics for invalid placements and unsupported instruction classes: scalar ops (`s_and_b32`), 64-bit ops (`v_add_f64`), non-`src0` usage, `REV` opcodes, and `v_writelane_b32` on VI/GFX9. The important symbols are the operand aliases `lds_direct` / `src_lds_direct` and the `NOGFX9` `FileCheck` prefix driven by `not llvm-mc ... -filetype=null`. Integration-wise this protects AMDGPU operand validation in the assembler; the main risk is brittleness because checks pin exact error text and source columns. Study note: this file documents the semantic rule set for `lds_direct` more clearly than implementation comments would.
