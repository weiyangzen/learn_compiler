# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8-fake16.s

Source group: `group-006783-46d7080f0f39`
Grouped report: `Docs/researches/groups/group-006783-46d7080f0f39_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8-fake16.s`

This is an LLVM MC regression test for GFX11 AMDGPU VOP3 instructions with `dpp8` lane-permute modifiers while `-real-true16` is disabled, so the assembler exercises the “fake16” encoding path. The `RUN:` lines drive `llvm-mc` for `gfx1100` in both wave32 and wave64 modes, checking both emitted encodings and expected diagnostics via `FileCheck`.

Important configuration and symbols:
- `-mcpu=gfx1100`, `-mattr=+wavefrontsize32/-64,-real-true16` define the target mode under test.
- Check prefixes split expectations by architecture/mode: `GFX11`, `W32`, `W64`, `GFX11-ERR`, `W32-ERR`, `W64-ERR`.
- The file is almost entirely instruction samples plus expected byte encodings, covering many VOP3+DPP8 forms: arithmetic, min/max/med3, pack/convert, dot2, carry-out variants, and mixed-width fake16 cases.
- Modifier coverage is broad: `dpp8:[...]`, `fi:0/1`, `clamp`, `mul:2/4`, `div:2`, abs/neg source modifiers, literals (`-1`, `0.5`, `0`), special scalar operands (`vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `ttmp15`, `src_scc`, `null`), and `op_sel:[...]`.

Dependencies and integration role:
- Depends on LLVM’s AMDGPU assembler/parser/encoder and the LLVM test harness (`llvm-mc`, `FileCheck`).
- Acts as a target-specific conformance suite for the MC layer: it verifies operand legality, wavefront-sensitive register rules, special-register encodings, and exact emitted bytes for fake16-capable VOP3+DPP8 instructions.
- The wave-size split is especially important for carry/condition operands such as `v_add_co_u32_e64_dpp`, `v_sub_co_u32_e64_dpp`, `v_cndmask_b16_e64_dpp`, where scalar pair vs single-lane register forms differ between wave32 and wave64.

Risks and maintenance concerns:
- The file is highly enumerative and brittle: any encoder bit-layout change or diagnostic wording change can cause many failures at once.
- Coverage is wide but shallow: it validates assembly syntax and emitted bytes, not execution semantics.
- There is visible duplication across instruction families and repeated fake16/op_sel patterns, which increases maintenance cost and makes omissions hard to spot.
- Error checks rely on exact parser rejection points for invalid `op_sel` and invalid scalar/vector operand classes.

Study notes:
- `fi:1` consistently flips encoding bits associated with fake16 handling; compare adjacent pairs to isolate that field.
- `op_sel` is only accepted for certain packed/16-bit forms; `v_dot2_*` explicitly rejects some `op_sel` layouts and scalar inputs on vector-only operands.
- The file is useful as a map of which VOP3+DPP8 instructions permit SGPR/special-register third operands versus strict VGPR-only inputs.
- The last block is the most informative for understanding operand-selection rules under fake16, because it isolates `op_sel` bit effects without changing the base opcode.
