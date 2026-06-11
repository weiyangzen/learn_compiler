# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_alias.s

Source group: `group-006811-9788ec7b4e05`
Grouped report: `Docs/researches/groups/group-006811-9788ec7b4e05_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vop3p_alias.s`
- Purpose: alias/canonicalization check for one gfx1250 VOP3P mnemonic spelling.
- Important configuration: single `llvm-mc ... -mcpu=gfx1250 -show-encoding` run with `FileCheck`.
- Important symbols: source uses `v_fma_mix_f32_f16`; expected disassembly canonicalizes to `v_fma_mix_f32`.
- Dependencies: mnemonic alias table and asm printer normalization, not just raw encoding selection.
- Integration role: protects user-facing assembler compatibility for an alternate mnemonic while ensuring one canonical printed form.
- Risks: only one alias case is covered; no negative cases or cross-GPU gating here.
- Study notes: this file complements the main encoding test by checking spelling normalization rather than feature enablement.
