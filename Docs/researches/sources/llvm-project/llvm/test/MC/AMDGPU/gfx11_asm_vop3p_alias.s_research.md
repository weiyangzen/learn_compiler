# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_alias.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_alias.s`
Purpose: verifies assembler aliases for signed-looking dot-product mnemonics on GFX11 print back to the canonical internal names.

Important symbols/configuration: `v_dot4_i32_i8` is expected to assemble/print as `v_dot4_i32_iu8`, and `v_dot8_i32_i4` as `v_dot8_i32_iu4`. The `RUN` line again uses `llvm-mc -show-encoding` and `FileCheck`.

Dependencies: same MC test stack as the main VOP3P file, but this one specifically depends on mnemonic alias tables and asm-printer canonicalization.

Integration role: protects user-facing compatibility for accepted alias spellings while ensuring LLVM normalizes them to one canonical opcode spelling and encoding.

Risks: tiny surface area, so it only proves these two aliases. If alias policy changes, failures may be printer-facing rather than encoder-facing.

Study notes: useful for understanding that some apparent signed/unsigned name variants are only parser aliases, not distinct encodings.
