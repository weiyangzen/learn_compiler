# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_alias.s

Source group: `group-006799-2459a1833255`
Grouped report: `Docs/researches/groups/group-006799-2459a1833255_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_alias.s`
Purpose: focused alias regression test for integer `v_cmpx_tru_*` mnemonics on GFX11. It verifies these aliases assemble to the canonical `v_cmpx_t_*_e32` forms.

Important symbols/configuration:
- `RUN:` uses `llvm-mc -triple=amdgcn -mcpu=gfx1100 -mattr=+wavefrontsize64`.
- `FileCheck -check-prefix=GFX11` expects canonical output, not the alias spelling.
- Covered aliases:
  - `v_cmpx_tru_i32` -> `v_cmpx_t_i32_e32`
  - `v_cmpx_tru_u32` -> `v_cmpx_t_u32_e32`
  - `v_cmpx_tru_i64` -> `v_cmpx_t_i64_e32`
  - `v_cmpx_tru_u64` -> `v_cmpx_t_u64_e32`

Dependencies:
- Same MC-layer tooling as the main file: `llvm-mc` and `FileCheck`.
- Relies on AMDGPU mnemonic alias definitions being present in the assembler tables.

Integration role:
- Complements the large encoding matrix by isolating alias canonicalization for integer true-comparison spellings.
- Protects user-facing assembly compatibility when backend canonical names remain `v_cmpx_t_*`.

Risks:
- Very small surface area: only four aliases, only wave64, and only integer widths.
- No negative tests, so ambiguous or conflicting alias behavior would not be caught unless it changes emitted canonical text/encoding.

Study notes:
- This file is about spelling normalization more than opcode diversity.
- It is useful when debugging parser alias tables separately from the full encoding matrix in the larger companion test.
