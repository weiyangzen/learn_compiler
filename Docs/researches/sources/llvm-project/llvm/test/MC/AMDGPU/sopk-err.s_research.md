# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopk-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopk-err.s`
- Purpose: Negative tests for `SOPK` immediates, `hwreg`/structured register operands, hardware-register support by GPU generation, and signed/unsigned immediate bounds.
- Important symbols/config: Covers `s_setreg_b32`, `s_setreg_imm32_b32`, `s_getreg_b32`, `s_cbranch_i_fork`, and small-immediate compare/multiply instructions like `s_cmpk_le_u32`, `s_mulk_i32`.
- Dependencies: Assembler structured operand parser for `hwreg(...)` and `{id:, offset:, size:}` forms; target matrix spans `SICI`, `VI`, `GFX9`, `GFX10`, `GFX11`.
- Integration role: Protects both grammar correctness and per-generation hardware-register namespace validation.
- Risks: Hardware register IDs are reused/reinterpreted across generations; structured syntax validation has many edge cases and duplicate-field traps.
- Study notes: Good reference for exact diagnostic strings emitted by `hwreg` parsing and for where hardware-register names become legal.
