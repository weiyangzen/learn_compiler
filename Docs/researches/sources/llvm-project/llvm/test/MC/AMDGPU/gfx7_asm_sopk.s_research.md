# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_sopk.s

Source group: `group-006877-a90b62b50b8c`
Grouped report: `Docs/researches/groups/group-006877-a90b62b50b8c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_sopk.s`

Purpose: encoding test for GFX7 SOPK instructions, where a scalar destination/source is paired with a 16-bit inline immediate or hardware-register selector. It validates both register-number mapping and immediate packing.

Important symbols/configuration:
- Same `llvm-mc`/`FileCheck` harness against `-mcpu=bonaire`.
- Covered instructions include arithmetic/control (`s_addk_i32`, `s_mulk_i32`, `s_cbranch_i_fork`), conditional move/compare (`s_cmovk_i32`, `s_cmpk_*`), register access (`s_getreg_b32`, `s_setreg_b32`, `s_setreg_imm32_b32`), and plain move (`s_movk_i32`).
- Named scalar/special registers are stressed heavily: `exec_hi/lo`, `flat_scratch_hi/lo`, `m0`, `s103`, `tba_hi/lo`, `tma_hi/lo`, `ttmp11`, `vcc_hi/lo`, plus 64-bit pairs such as `exec`, `vcc`, `s[2:3]`.
- `s_getreg_b32` and `s_setreg_b32` are notable because the printed check canonicalizes immediates like `0x3141` into `hwreg(HW_REG_MODE, 5, 7)`, showing assembler-side decoding of packed hwreg fields.
- `s_setreg_imm32_b32` verifies the extended encoding with an appended 32-bit literal.

Dependencies/integration role:
- Exercises AMDGPU SOPK parsing, immediate-width handling, scalar register aliasing, packed `hwreg(...)` decoding/printing, and byte encoding.
- Important for any consumer relying on stable textual assembly for hardware register access or scalar immediate ops.

Risks:
- Some opcode encodings are visually close across signed/unsigned compare families; copy/paste drift is a realistic maintenance hazard.
- Canonical pretty-printing of `hwreg(...)` means failures can come from printer changes as much as parser/encoder changes.
- Pair-register forms in `s_cbranch_i_fork` rely on correct 64-bit register-pair alias tables, which are easy to regress separately from ordinary scalar registers.

Study notes:
- SOPK tests are useful for spotting register encoding conventions: low-byte immediate first, register/opcode in the upper bytes.
- The contrast between raw immediate input and normalized `hwreg(...)` output is one of the highest-value parts of this file.
- `0x3141` and `0xc1d1` are reused as friendly positive/signed-looking 16-bit cases.
