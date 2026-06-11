# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_features.s

Source group: `group-006792-819124932f22`
Grouped report: `Docs/researches/groups/group-006792-819124932f22_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3p_features.s`
Purpose: targeted feature-focused tests for defaulting and canonicalization rules, rather than broad opcode enumeration.

Important symbols/configuration: it probes how omitted/default `op_sel` and `op_sel_hi` are printed for `v_pk_add_u16`, including equivalence classes where explicit defaults disappear from canonical output. It separately checks `v_pk_fma_f16` source-2 selection semantics, `neg_lo`/`neg_hi` bit behavior, and a small DOT block covering `v_dot4_*`, `v_dot8_*`, and `v_dot2_*` with modifier printing. The checks show that some defaults are normalized away while non-default choices remain explicit.

Dependencies: parser/printer canonicalization rules are central here; the encoder matters, but the core contract is which modifiers are semantically default and how they affect the final encoding bytes.

Integration role: this is the “behavioral semantics” companion to the giant opcode matrix. It verifies the frontend-visible rules for modifier defaults and pretty-print normalization that other generated tests may obscure.

Risks: because this file asserts canonical pretty-printing policy, it is sensitive to any intentional UI change in asm syntax. Its DOT coverage is illustrative, not exhaustive.

Study notes: this is the best file for understanding LLVM’s normalization rules. The paired lines where explicit defaults collapse to the same checked output reveal which modifier states are encoded as architecturally neutral defaults on GFX11.
