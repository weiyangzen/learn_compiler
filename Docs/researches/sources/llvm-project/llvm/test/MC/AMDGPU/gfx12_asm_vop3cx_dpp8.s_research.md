# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3cx_dpp8.s

Source group: `group-006844-b43dfc6fb12c`
Grouped report: `Docs/researches/groups/group-006844-b43dfc6fb12c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3cx_dpp8.s`
- Purpose: positive MC encoding test for the same GFX12 `v_cmpx_*_e64_dpp` DPP8 compare family, but with `+real-true16`, so half-precision operands use explicit lane halves like `v1.l` and `v1.h`.
- Important configuration: four `RUN` lines cover `gfx1200` and `gfx1310`, each for wave32 and wave64. This widens ASIC coverage versus the fake16 companion file.
- Important symbols/patterns: `.l/.h` half-register notation; emitted `op_sel:[...]` for high-half or mixed-half forms; `fi:1`; scalar/immediate second operands; abs/neg/clamp on floating-point compares.
- Dependencies: same LLVM MC/FileCheck pipeline plus assembler support for true16 operand subregister syntax and canonical pretty-printing.
- Integration role: validates that true16 operand spelling is accepted and normalized into the expected `op_sel` form in disassembly comments while preserving encoding compatibility.
- Risks: still only positive cases; no explicit rejection tests for illegal half selections. Integer/float coverage is strong, but only compare instructions are exercised.
- Study notes: high-half uses like `v1.h, v2.h` surface `op_sel:[1,1]`; mixed halves surface `op_sel:[1,0]` or `[0,1]`. This file is the concrete bridge between user-facing half syntax and encoded operand-select bits.
