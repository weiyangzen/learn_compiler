# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-modifiers.s`
- **Purpose:** Positive coverage for VOP1/VOP2/VOP3 modifier semantics on `tonga`, especially inline constants, literal fallback, neg/abs normalization, and output modifiers like `clamp`, `mul:2`, `div:2`.
- **Important symbols/configuration:** One `RUN` line with `FileCheck`; comments explain normalization rules such as `abs(1/(2*pi))` collapsing to the same inline constant, or VOP1 requiring literal fallback where VOP3 can encode modifiers on inline constants.
- **Dependencies:** Depends on assembler canonicalization and exact encodings, not just acceptance. It covers f16/f32/f64, compare ops, cube ops, and scalar-input conversion ops where output modifiers occupy control bits.
- **Integration role:** Documents how the MC layer canonicalizes modifier expressions and chooses between e32 inline-constant forms, e32 literal forms, and forced e64 forms.
- **Risks:** This test couples syntax normalization with encoding selection, so changes in pretty-printing or cost heuristics can cascade. Comments note nuanced cases where literal rules differ between VOP1 and VOP3.
- **Study notes:** This is the clearest file for understanding AMDGPU modifier semantics: VOP3 can represent neg/abs on inline constants directly, while simpler encodings sometimes need literal materialization or promotion to e64.
