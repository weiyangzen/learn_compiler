# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopc.s

Source group: `group-006884-a0d043e1060e`
Grouped report: `Docs/researches/groups/group-006884-a0d043e1060e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopc.s`
Purpose: assembler encoding test for GFX8/Tonga scalar compare-class instructions and adjacent scalar control ops in the `SOPC` opcode space. It checks that `llvm-mc -triple=amdgcn -mcpu=tonga -show-encoding` emits exact bytes for many operand forms.

Important symbols/configuration:
- Auto-generated `FileCheck` assertions from `utils/update_mc_test_checks.py`; the file is data-heavy and intended to be mechanically regenerated.
- Instruction families covered: `s_bitcmp0_*`, `s_bitcmp1_*`, `s_cmp_*` for signed/unsigned 32-bit and 64-bit variants, plus `s_set_gpr_idx_on` and `s_setvskip`.
- Operand coverage is broad: SGPRs (`s1`, `s101`, `s[2:3]`, `s[100:101]`), special scalar aliases (`exec[_hi/_lo]`, `flat_scratch[_hi/_lo]`, `m0`, `tba[_hi/_lo]`, `tma[_hi/_lo]`, `ttmp11`, `vcc[_hi/_lo]`), and pseudo-source condition operands (`src_execz`, `src_scc`, `src_vccz`).
- Literal constants exercise inline-constant encodings (`-1`, `-4.0`, `0`, `0.5`) and full literal fallback via `0xff` followed by little-endian 32-bit payload bytes.

Dependencies/integration role:
- Depends on LLVM MC’s AMDGPU assembler, operand parser, register alias tables, inline-constant tables, and encoder for GFX8.
- Serves as a regression net for operand-class resolution: 32-bit vs 64-bit scalar sources, special-register aliases, literal encoding, and pretty-print canonicalization such as `gpr_idx(...)`.

Risks:
- Because the checks are auto-generated and exhaustive, hand edits are easy to desynchronize from the real encoder.
- The file mixes true compares with control-like ops (`s_set_gpr_idx_on`, `s_setvskip`), so opcode-space refactors can break unexpected lines.
- Canonical printed forms matter: some inputs are normalized in `CHECK`, so parser and printer bugs can hide unless both directions are understood.

Study notes:
- The third byte distinguishes many opcode families (`0x0c`..`0x13` etc.); compare rows across otherwise identical operands to see opcode numbering.
- For 64-bit forms, register pairs are encoded by the low SGPR index of the pair.
- `s_set_gpr_idx_on` is useful for seeing how a raw bitmask immediate is rendered back as `gpr_idx(SRC0,...)`.
