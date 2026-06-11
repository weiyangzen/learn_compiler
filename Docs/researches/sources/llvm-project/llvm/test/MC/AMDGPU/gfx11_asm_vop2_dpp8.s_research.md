# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_dpp8.s

Source group: `group-006775-69f70d96afa7`
Grouped report: `Docs/researches/groups/group-006775-69f70d96afa7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop2_dpp8.s`
Purpose: positive assembler test for GFX11 VOP2 DPP8 encoding under `+real-true16`, covering both scalar-width-sensitive carry/condition instructions and packed half-register true16 syntax.
Important configuration: uses `gfx1100`, both wavefront sizes, `+real-true16`, and checks encodings plus mode-specific error cases through `FileCheck`.
Important symbols/patterns: DPP8 forms use `dpp8:[7,6,5,4,3,2,1,0]`; true16 half operations appear as `v5.l`/`v5.h`; `fi` toggling and canonical `*_dpp` output are checked across arithmetic, logical, conversion, and dot-product instructions.
Dependencies: relies on AMDGPU MC operand validation for true16 subregister syntax, DPP8 encoding emission, and `vcc`/`vcc_lo` legality tied to wavefront size.
Integration role: this is the true16 counterpart to the fake16 DPP8 file, ensuring the assembler accepts sub-dword lane operands and prints canonical encodings consistently.
Risks/study notes: the test mixes alias, encoding, and operand-validation concerns in one file, so a failure may not immediately reveal whether the regression is parsing, canonicalization, or bit emission; compare directly against `gfx11_asm_vop2_dpp8-fake16.s` to understand true16 vs fake16 operand surface differences.
