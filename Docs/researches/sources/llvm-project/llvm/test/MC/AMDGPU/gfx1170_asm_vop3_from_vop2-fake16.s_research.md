# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2-fake16.s

Source group: `group-006763-4f43ea746067`
Grouped report: `Docs/researches/groups/group-006763-4f43ea746067_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop3_from_vop2-fake16.s`
Purpose: positive VOP2-to-VOP3 E64 coverage for numeric min/max instructions in fake16 mode, with encode/decode round-trip checks.

Important symbols/configuration: tests `v_max_num` and `v_min_num` for `f16`, `f32`, and `f64`; source operands span VGPRs, SGPRs, special regs (`vcc_*`, `exec_*`, `ttmp*`, `m0`, `null`, `src_scc`), and literals including inline and literal-constant forms. Modifier coverage includes abs/neg, `clamp`, `mul`, and `div`.

Dependencies/integration: stresses operand-class selection, literal folding, and VOP3 modifier packing in the MC layer; `%extract-encodings` ensures the disassembler reconstructs canonical text.

Risks/study notes: dense operand-matrix test; useful for understanding which constants become inline literals versus trailing literal words, especially `0xfe0b` and `0xaf123456`.
