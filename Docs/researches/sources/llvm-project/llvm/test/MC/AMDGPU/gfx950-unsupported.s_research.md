# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx950-unsupported.s

Source group: `group-006886-4f3cd11fd65a`
Grouped report: `Docs/researches/groups/group-006886-4f3cd11fd65a_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx950-unsupported.s`
- Purpose: negative coverage for instructions/forms that remain unsupported on gfx950, including both general-gfx950 mode and explicit wave32 mode.
- Important configuration: two `RUN` lines compare plain `gfx950` vs `gfx950 -mattr=+wavefrontsize32,-wavefrontsize64`; checks use `ERR` and `W32-ERR`.
- Important symbols: unsupported `v_mfma_*_xf32` matrix instructions and `ds_read_*_tr_*` forms with operand-shape/offset validation on normal gfx950, but full instruction rejection in wave32 mode.
- Dependencies: opcode availability by subtarget feature, wavefront-size gating, operand validators for DS transformed-read instructions.
- Integration role: distinguishes “bad syntax on a supported opcode” from “opcode entirely unavailable under this wavefront configuration,” which is important for backend feature modeling.
- Risks: duplicated MFMA cases make the file long and harder to scan; some failures can flip between operand-validation and feature-gating depending on parser ordering, making regressions subtle.
- Study notes: the key lesson is that gfx950 support is conditional: some ops exist only in particular execution modes, and the test deliberately checks both semantic layers.
