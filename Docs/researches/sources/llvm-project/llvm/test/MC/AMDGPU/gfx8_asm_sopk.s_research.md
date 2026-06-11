# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopk.s

Source group: `group-006884-a0d043e1060e`
Grouped report: `Docs/researches/groups/group-006884-a0d043e1060e_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopk.s`
Purpose: encoding test for GFX8 `SOPK` scalar instructions, where a scalar destination/source register is paired with a 16-bit immediate or encoded hardware-register selector.

Important symbols/configuration:
- Same `llvm-mc` + `FileCheck` pattern, targeting `-mcpu=tonga`.
- Covered instructions include arithmetic/control (`s_addk_i32`, `s_mulk_i32`, `s_movk_i32`, `s_cmovk_i32`), compare-immediate variants (`s_cmpk_*`), branch-like `s_cbranch_i_fork`, and register access ops (`s_getreg_b32`, `s_setreg_b32`, `s_setreg_imm32_b32`).
- The immediate field is exercised with both `0x3141` and `0xc1d1`, showing raw 16-bit little-endian placement in the first two bytes.
- Register coverage again stresses alias handling: `exec_hi/lo`, `flat_scratch_hi/lo`, `m0`, `tba_hi/lo`, `tma_hi/lo`, `ttmp11`, `vcc_hi/lo`, ordinary SGPRs, and 64-bit SGPR pairs for `s_cbranch_i_fork`.
- `s_getreg_b32` / `s_setreg_b32` demonstrate canonical printing of packed hardware-register selectors: `0x3141` becomes `hwreg(HW_REG_MODE, 5, 7)`; noncanonical `0xc1d1` stays numeric-like `hwreg(17, 7, 25)`.

Dependencies/integration role:
- Exercises AMDGPU SOPK encoder logic, SGPR/register-pair operand validation, immediate packing, and hardware-register pretty-printing.
- Important for assembler/disassembler ABI stability because these instructions embed compact immediate/control fields instead of literal extensions.

Risks:
- Signedness/canonicalization can be subtle: the same opcode family may print differently depending on operand class and printer rules.
- `s_cmpk_*` variants split signed/unsigned and strict/non-strict comparisons across nearby opcodes; off-by-one opcode bugs would fit this file’s failure pattern.
- Hardware-register selector decoding is packed-bit logic; printer regressions can change readable `hwreg(...)` output without changing bytes.

Study notes:
- Compare `s_movk_i32` vs `s_cmovk_i32` vs `s_cmpk_*` rows to map opcode-byte families.
- `s_setreg_imm32_b32` is the only 8-byte form here: 4-byte instruction header plus trailing 32-bit immediate payload.
- `s_cbranch_i_fork` is a good example of a SOPK instruction taking a 64-bit SGPR pair operand rather than a simple SGPR.
