# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3p.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3p.s`
- **Purpose:** Positive encoding coverage for GFX9 packed VOP3P instructions and their packed-lane modifiers.
- **Important symbols/configuration:** Tests `op_sel`, `op_sel_hi`, `neg_lo`, `neg_hi`, and `clamp` on `v_pk_*` mnemonics, especially `v_pk_add_u16` and `v_pk_fma_f16`. Encodings show which modifier combinations are canonicalized away versus emitted into control bits.
- **Dependencies:** Uses `llvm-mc` and `FileCheck` exact encodings. This is ABI/tooling relevant because packed-lane modifier bits are encoded densely into the instruction control bytes.
- **Integration role:** Defines the canonical textual/bit-level contract for VOP3P assembly on GFX9, complementing `vop3p-err.s` by showing accepted syntax and canonical printing.
- **Risks:** Because some default modifier combinations print as if omitted, printer canonicalization changes can ripple through many checks. Packed modifier fields are easy to break during backend refactors because one bit flip changes multiple logical behaviors.
- **Study notes:** This file is best used to decode control-byte semantics: `op_sel` chooses low/high halves per source, `op_sel_hi` affects destination high-half behavior, and `neg_lo`/`neg_hi` negate individual halves independently.
