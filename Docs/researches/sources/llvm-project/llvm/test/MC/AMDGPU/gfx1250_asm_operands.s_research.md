# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_operands.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_operands.s`
Purpose: validates newly available GFX1250-only special operands and hardware registers.

Important symbols/configuration: special register names `src_flat_scratch_base_lo/hi`, `shared_base`, `shared_limit`, and hardware registers `HW_REG_XNACK_STATE_PRIV`, `HW_REG_XNACK_MASK`, `HW_REG_IB_STS2`. Negative checks ensure `gfx1200` rejects unsupported names.

Dependencies: `llvm-mc`/`FileCheck`; AMDGPU operand tables for special SGPR-like sources and `hwreg(...)` decoding.

Integration role: protects operand-name availability and aliasing, not full instruction families. It confirms both symbolic and numeric `hwreg` forms map to the intended encodings.

Risks: name-table regressions can silently break assembly compatibility. Alias pairs like `shared_base`/`src_shared_base` and `shared_limit`/`src_shared_limit` are especially easy to desynchronize.

Study notes: the same encoding is expected for alias spellings, and `s_mov_b64` from a 32-bit-named source operand is used to validate widening behavior at the syntax layer.
