# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop1_dpp16-fake16.s

Source group: `group-006868-ea821ba077aa`
Grouped report: `Docs/researches/groups/group-006868-ea821ba077aa_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_vop3_from_vop1_dpp16-fake16.s`
This is the companion MC regression test for GFX13 DPP16 variants of selected VOP1-derived half-precision ops in fake16 mode. The `RUN:` lines use `-mattr=-real-true16`, so the assembler/disassembler path being tested is specifically the non-true16 representation of f16 DPP instructions.

Key visible coverage:
- Tested op families are `v_ceil_f16`, `v_floor_f16`, `v_rcp_f16`, `v_sqrt_f16`, `v_rsq_f16`, `v_log_f16`, and `v_exp_f16`, all in `e64_dpp` form.
- DPP controls are exercised across the main addressing modes: `quad_perm:[...]`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, and `row_xmask`.
- Control fields are explicitly verified in disassembly and bytes: `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.
- Source/result modifiers are combined with DPP controls in later cases: `mul:2`, `mul:4`, `clamp`, `div:2`, and neg/abs (`-|v255|`).

Dependencies and integration role:
- Depends on `llvm-mc`, `%extract-encodings`, and `FileCheck` like the first file, but targets the fake16 DPP path instead of the real-true16 VOP3 path.
- Serves as regression coverage for AMDGPU MC parsing and printing of the extra DPP control word layered onto VOP3 unary half ops.

Risks and notable details:
- DPP tests are sensitive to both opcode encoding and pretty-print defaults; even changes to default `row_mask:0xf bank_mask:0xf` printing will break many checks.
- Because this is fake16 mode, it should be read separately from the true16 file; mixing expectations between the two modes would be a common source of confusion.
- The fixed `0xfa,0x00,0x00,0x00`-style middle bytes across many cases suggest a shared DPP carrier encoding, with later bytes holding the varying DPP selector/control fields.

Study notes:
- The canonical disassembly often prints default masks even when not written in the source; that is part of what this test is validating.
- Comparing cases side by side is useful for locating where DPP selector changes live in the final encoding bytes versus where arithmetic modifiers like `mul`/`div` live.
- This file is narrower than the first one: it is about DPP control encoding semantics, not general operand-class coverage.
