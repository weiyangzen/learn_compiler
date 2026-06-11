# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopc_fake16_promote.s

Source group: `group-006846-027626b63e69`
Grouped report: `Docs/researches/groups/group-006846-027626b63e69_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopc_fake16_promote.s`
Purpose: MC test for gfx12 fake16 VOPC promotion behavior. It checks that unsuffixed fake16 compare mnemonics are promoted to legal `*_e64` or `*_e64_dpp` encodings in one wavefront mode, while the same source is rejected in the other.

Important symbols/configuration:
- Four `RUN` lines split behavior by wave size and output mode:
  - `-show-encoding` with `W32` and `W64`
  - `-filetype=null` diagnostics with `W32-ERR` and `W64-ERR`
- Core mode switch: `-mattr=-real-true16,+wavefrontsize32` versus `+wavefrontsize64`.
- Representative promoted outputs:
  - `v_cmp_*_f16_e64`
  - `v_cmp_*_i16_e64`
  - `v_cmp_*_u16_e64`
  - `_dpp` encodings for `dpp8` and `quad_perm`
- Destination polarity is part of the mode test:
  - `vcc` forms are valid in `W64` and rejected in `W32`
  - `vcc_lo` forms are valid in `W32` and rejected in `W64`

Dependencies:
- LLVM AMDGPU MC layer for promotion from mnemonic-level fake16 forms to concrete `e64` encodings.
- `FileCheck` for both encoding bytes and diagnostics.
- Assembler support for DPP syntax (`dpp8`, `quad_perm`, implicit `row_mask`/`bank_mask` printing).

Integration role:
- Regression test for assembler canonicalization rules under fake16 mode on gfx12.
- Verifies not just acceptance, but exact emitted encoding bytes, so it anchors ABI/tooling-visible instruction selection at the assembler level.
- Exercises the same operand space as the error test, but here to prove legal promotion paths.

Risks:
- Encoding-byte checks are precise but brittle; any intentional encoding/printer normalization requires mass updates.
- The file is long and repetitive, so omissions are hard to notice manually.
- It tests assembler behavior only; it does not validate downstream execution semantics.

Study notes:
- The main invariant is wave-size-dependent destination legality: `vcc` maps to wave64-style behavior, `vcc_lo` to wave32-style behavior.
- `dpp8`/`quad_perm` promotion is important because they become explicit `_e64_dpp` forms rather than plain `_e64`.
- The opcode families mirror the error file, making the pair a useful “illegal vs promoted legal” comparison set for gfx12 fake16 handling.
