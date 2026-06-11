# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop1.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop1.s`
- Purpose: Large baseline suite for VOP1 encodings on SI/CI/VI, including conversions, math ops, special moves, and VI-only half-precision additions.
- Important symbols/config: Splits checks by `SICI`, `CI`, `VI`, `NOSI/NOSICI/NOVI`; also forces `e32` encoding on selected instructions and checks target gating for legacy/clamp/f16 instructions.
- Dependencies: VOP1 opcode tables, alias printer, target feature gating, and operand-class validation.
- Integration role: Core assembler conformance file for one-operand vector ALU instructions across major AMDGPU generations.
- Risks: Opcode numbers shift significantly between SI and VI; many lines also depend on mnemonic aliasing (`v_fract_f32`, `v_rcp_f32`, etc.), so table or printer changes can fan out widely.
- Study notes: Use this file as the primary map of VOP1 opcode evolution and of which f16/legacy instructions are VI-only.
