# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp16.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop1_dpp16.s`
Purpose: same DPP16 coverage as above, but in real-true16 mode with explicit `.l`/`.h` operands where applicable. Important differences are lane-qualified operands for f16/bf16 and converters, and tests that `.h` selects distinct encodings. Dependencies remain gfx1250 feature gating and DPP printer/encoder behavior. Integration role: confirms DPP16 combines correctly with true16 subregister addressing rather than only whole-register fake16 syntax. Study note: this file is the clearest source for how lane selection and DPP control share encoding space.
