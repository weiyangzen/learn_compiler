# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_features.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_features.s`
- Purpose: feature-oriented GFX12 assembly test covering nontrivial operand allowances and ordering rules rather than one opcode family.
- Important symbols/config: VOP3 DPP allows SGPR/inlinable constants in `src1`; exercises `dpp8`, multiple row transforms, `row_share`, `row_xmask`, `bound_ctrl`, `fi`, abs/neg modifiers, compare destinations (`vcc_lo`, SGPRs, `ttmp15`), and CPol operand ordering for image/global/buffer/tbuffer ops with `th` and `scope`.
- Dependencies/integration: cross-cuts parser and encoder behavior in DPP, compare, memory, and image instructions; validates that named policy operands can appear in different orders but normalize identically.
- Risks: mixed-purpose file makes failures less localized; order-insensitive operand parsing is a common regression point.
- Study notes: this is the clearest local demonstration that GFX12 loosened some VOP3 DPP operand-class restrictions and standardized memory policy operand normalization.
