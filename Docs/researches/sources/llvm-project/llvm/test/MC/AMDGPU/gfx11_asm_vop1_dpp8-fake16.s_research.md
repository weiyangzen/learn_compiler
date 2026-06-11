# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp8-fake16.s

Source group: `group-006771-c4766e9032be`
Grouped report: `Docs/researches/groups/group-006771-c4766e9032be_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp8-fake16.s`
Purpose: positive test for GFX11 VOP1 DPP8 encodings in `-real-true16` mode, where f16 operations use “fake16” full-vector register syntax rather than `.l` / `.h` subregister syntax.

Important configuration and syntax:
- Runs `llvm-mc` for `gfx1100` with `-mattr=-real-true16` and both wavefront sizes.
- Tests a narrow subset of fake16-capable ops: `v_ceil_f16`, `v_exp_f16`, `v_floor_f16`, `v_log_f16`, `v_rcp_f16`, `v_rsq_f16`, `v_sqrt_f16`.
- Uses DPP8 selectors only, e.g. `dpp8:[7,6,5,4,3,2,1,0]`, plus `fi:0`/`fi:1`.
- Checked output always canonicalizes to `_dpp` spellings.

Dependencies and integration role:
- Depends on the same MC assembler/encoder path as the DPP16 tests, but specifically covers the fake16 mode split.
- Complements the true16 DPP8 test by proving that the assembler accepts whole-register f16 operands when `real-true16` is disabled.

Risks and study notes:
- Coverage is intentionally selective; it establishes mode behavior rather than exhaustively enumerating all fake16 VOP1 ops.
- It is useful for comparing with the true16 DPP8 file: fake16 uses `v5`/`v1`, not `v5.l`/`v1.h`.
- The `fi` bit is directly visible in the first encoding byte (`0xe9` vs `0xea` in these cases), making this a compact study file for DPP8 fake16 encoding patterns.
