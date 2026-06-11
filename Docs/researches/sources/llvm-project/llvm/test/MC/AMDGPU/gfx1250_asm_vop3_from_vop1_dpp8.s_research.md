# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp8.s

Source group: `group-006810-19d6955307c4`
Grouped report: `Docs/researches/groups/group-006810-19d6955307c4_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp8.s`
- Purpose: DPP8 encoding test for the same VOP1-origin `gfx1250` `e64_dpp` instructions, but with `+real-true16` enabled so half-lane operand spelling is explicit.
- Important configuration: `llvm-mc ... -mcpu=gfx1250 -mattr=+real-true16 -show-encoding`; negative run asserts `gfx1200` rejects these instructions.
- Important symbols/features: `dpp8:[7,6,5,4,3,2,1,0]` is the primary lane-control operand. The file checks low/high half register forms (`v5.l`, `v5.h`, `v128.h`), `op_sel` emission for upper-half operands, `byte_sel` for FP8/BF8 conversions, and flags like `fi`, `mul`, `div`, `clamp`. It covers the same visible opcode families as the fake16 file.
- Dependencies/integration role: validates the real-true16 parsing path and exact encoding bytes for DPP8 on `gfx1250`; together with the fake16 variant, it documents the assembler surface for the same hardware feature under two attribute modes.
- Risks: tests are encoding-centric, so semantic mismatches in backend lowering or hardware behavior would not be caught. The file also relies on canonical pretty-printing, making it sensitive to disassembly text churn.
- Study notes: useful for understanding how the same opcode changes text form under `+real-true16`, especially `op_sel:[1,1]` and `op_sel:[1,0]` cases for BF16/FP8/BF8 conversions.
