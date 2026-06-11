# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp16-fake16.s

Source group: `group-006809-a539415632ed`
Grouped report: `Docs/researches/groups/group-006809-a539415632ed_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3_from_vop1_dpp16-fake16.s`
Purpose: MC test for `gfx1250` DPP16-enabled `e64_dpp` forms of VOP1-derived instructions, specifically under fake-16 mode (`-mattr=-real-true16`). It simultaneously verifies positive assembly/encoding on `gfx1250` and rejection on `gfx1200`.

Important symbols/configuration: first `RUN` uses `llvm-mc -mcpu=gfx1250 -mattr=-real-true16 -show-encoding` with `GFX1250`; second `RUN` uses `not llvm-mc -mcpu=gfx1200 -mattr=-real-true16 -filetype=null` checked by `GFX12-ERR`. The file focuses on DPP controls: `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`, plus ordinary source modifiers like `clamp`, `mul`, `div`, `abs/neg`, `op_sel`, and `byte_sel`.

Dependencies: depends on `llvm-mc`, `FileCheck`, the AMDGPU assembler/parser/printer, and target-feature gating between `gfx1250` and `gfx1200`. The negative checks also depend on diagnostic text stability for “instruction not supported on this GPU” and a couple of operand-diagnostic cases (`invalid operand`, `not a valid operand`).

Integration role: this file proves that newly supported gfx1250-only unary instructions gain DPP16 forms in fake16 mode, while older GPUs still reject them. It also verifies encoding of DPP control words appended to the base instruction encoding, and canonical printing of omitted/default flags (`bound_ctrl:0`, `fi:0` disappearing from output).

Risks: diagnostics are intentionally checked, so wording changes can break tests even if functionality is fine. Because defaults are canonicalized away, this file is sensitive to pretty-printer policy as much as encoder behavior. It samples a subset of opcodes rather than all VOP1-derived instructions, so future feature expansion could miss gaps if not mirrored here.

Study notes: each opcode is exercised through the same DPP control matrix, making it easy to compare control-field encodings across instructions. The `gfx1200` negative cases show these are feature-gated instructions, not merely syntax variants. The FP8/BF8 cases are especially useful because they combine DPP with `byte_sel`/`op_sel`, showing how packed fake16 selectors coexist with lane-permute controls.
