# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop-err.s`
- Purpose: Negative tests for VOP constant-bus restrictions across VOP1/VOP2/VOP3/VOPC instruction families.
- Important symbols/config: Uses SGPRs, `vcc`, `exec`, `flat_scratch_*`, `m0`, `ttmp*`, literals, and special implicit-read instructions like `v_movreld_b32`, `v_div_fmas_*`, `v_addc_u32`, `v_cndmask_b32`.
- Dependencies: Operand legality checker aware of constant-bus rules and implicit operands.
- Integration role: Prevents assembler from accepting encodings that hardware cannot issue due to scalar-source bus limits.
- Risks: These constraints are subtle and instruction-form dependent; a generic operand legalization refactor can easily over-accept illegal combinations.
- Study notes: The introductory comments group cases by instruction family and implicit read behavior; that grouping explains why similar-looking operands are legal in one form and illegal in another.
