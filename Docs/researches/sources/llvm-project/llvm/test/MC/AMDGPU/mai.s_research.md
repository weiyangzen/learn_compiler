# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai.s

Source group: `group-006898-72837bbb2f27`
Grouped report: `Docs/researches/groups/group-006898-72837bbb2f27_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai.s`
- Purpose: baseline MAI-era assembler test for GFX908, covering accumulator register moves (`v_accvgpr_read/write`) and many early MFMA forms.
- Important configuration: both RUN lines use `gfx908`; one checks encodings, the other checks diagnostics. `NOGFX908` assertions verify operand-class restrictions rather than GPU support failures.
- Important symbols/operands: `aN` accumulator registers, aliases `v_accvgpr_read`/`write`, inline constants like `-2.0`, and MFMA modifiers `cbsz`, `abid`, `blgp`. The file systematically varies VGPR vs ACCVGPR operands to show legal cross-class combinations.
- Dependencies/integration: exercises AMDGPU MC parser aliases, inline-constant handling, accumulator register encoding, and MFMA tuple encoding for several data types (`f32`, `f16`, `i8`, `bf16`).
- Risks/study notes: the test is mostly a combinatorial legality matrix, so it is useful for understanding operand encoding patterns but less useful for semantics. Error coverage for `v_accvgpr_write` clearly documents that only VGPRs or inline constants are valid sources.
