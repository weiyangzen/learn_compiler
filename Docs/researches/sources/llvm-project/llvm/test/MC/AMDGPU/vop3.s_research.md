# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3.s`
- **Purpose:** Broad foundational test suite for VOP3 encoding on pre-GFX9 generations, covering VOPC/VOP1/VOP2/VOP3 forms, modifiers, legacy f16/f32 behavior, integer clamp support, and interpolation instructions.
- **Important symbols/configuration:** `RUN` lines span `tahiti`, `hawaii`, `tonga`, and `gfx810`; prefixes `SICI`, `CI`, `VI`, `NOSI`, `NOCI`, `NOVI`, `NOSICI` encode generation-specific opcode numbers and rejection messages. The file also documents known printing quirks for `v_nop_e64`/`v_clrexcp_e64`.
- **Dependencies:** Depends on `llvm-mc` assembler/disassembler plus exact error strings. Encodings here are especially valuable because the same mnemonic often maps to different opcodes between SI/CI and VI.
- **Integration role:** This is the main pre-GFX9 VOP3 compatibility matrix, anchoring when instructions first appear, how modifiers are encoded, and when e64 forms are valid or explicitly unsupported.
- **Risks:** High maintenance cost: it mixes many instruction classes, multiple generations, alias spellings, and both success/failure checks. Relative-line diagnostics and generation-specific aliases make automated opcode refactors noisy.
- **Study notes:** Read it in blocks. Early sections teach VOPC/VOP1/VOP2 modifier encoding; later sections cover VI-only half/interpolation instructions and integer-clamp rules. It is effectively the canonical “old GCN VOP3 behavior” reference in this subset.
