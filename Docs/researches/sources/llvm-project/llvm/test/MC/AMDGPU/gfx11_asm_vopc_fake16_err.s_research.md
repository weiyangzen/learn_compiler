# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopc_fake16_err.s

Source group: `group-006795-3da7bfd4dd83`
Grouped report: `Docs/researches/groups/group-006795-3da7bfd4dd83_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopc_fake16_err.s`

Purpose: negative MC test for GFX11 AMDGPU assembly when `-real-true16,+wavefrontsize64` is active. It verifies that fake16 VOPC compare forms spelled explicitly as `_e32` are rejected, and that illegal modifier combinations also fail with the expected diagnostics.

Important symbols/configuration:
- `RUN:` invokes `llvm-mc` with `-triple=amdgcn -mcpu=gfx1100 -mattr=-real-true16,+wavefrontsize64 -filetype=null`, piping stderr into `FileCheck`.
- `GFX11` check prefix asserts exact error classes and line-relative locations via `:[[@LINE-1]]`.
- Instruction families covered include `v_cmp_class_f16_e32`, `v_cmp_eq_*16_e32`, `v_cmp_ge_*16_e32`, `v_cmp_gt_*16_e32`, `v_cmp_le_*16_e32`, `v_cmp_lt_*16_e32`, ordered/unordered FP variants, and signed/unsigned integer variants.
- Operand patterns probe edge cases: `v1`, `v127`, `v128`, `v255`, `vcc`, `vcc_lo`, `vcc_hi`, plus DPP modifiers `dpp8:[...]` and `quad_perm:[...]`.

Dependencies/integration role:
- Depends on `llvm-mc` diagnostic behavior and `FileCheck` matching.
- Sits in the AMDGPU MC regression suite to lock down assembler-side operand validation for fake16 compare instructions on GFX11, especially the interaction between opcode form, register class, and wavefront mode.

Risks:
- Very brittle to diagnostic wording and column shifts; every suffix/modifier form hard-codes an error position.
- Coverage is broad by enumeration, but semantic intent is repetitive; maintenance cost is high if opcode spellings or parser messages change.
- Because it only checks failure modes, it does not prove the corresponding legal promoted encodings elsewhere in this file.

Study notes:
- The dominant invariant is “fake16 `_e32` compare forms are invalid in this GPU/mode,” while appended DPP syntax changes the failure from operand-validity to “invalid operand for instruction.”
- `vcc` vs `vcc_lo` vs `vcc_hi` is used to exercise destination/source legality separately.
- `v127`/`v128` appears to probe register-number boundary handling in the parser/encoder path.
