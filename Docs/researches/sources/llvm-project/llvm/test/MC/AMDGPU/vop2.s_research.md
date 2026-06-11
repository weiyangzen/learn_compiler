# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop2.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop2.s`
- Purpose: Broad positive coverage for VOP2/VOP2-derived instructions on SI/CI/VI, including floating-point, integer, carry, packed, readlane/writelane, and VI-only f16/u16 forms.
- Important symbols/config: Exercises `e32` vs `e64`, inline/literal immediates, SGPR vs VGPR sourcing, carry-out SGPR destinations (`vcc`/`s[0:1]`), and many mnemonic aliases.
- Dependencies: VOP2/VOP3 encoding tables, literal/immediate encoders, target feature gating, and alias printing.
- Integration role: Main executable specification for two-operand vector ALU instruction encoding and operand-form selection across generations.
- Risks: This file mixes truly VOP2-native encodings with instructions that switch to VOP3 on newer GPUs; opcode/form selection bugs can be subtle.
- Study notes: Watch for three recurring themes: SI-vs-VI opcode renumbering, `e32` vs `e64` operand flexibility, and VI-only half-precision/integer extensions.
