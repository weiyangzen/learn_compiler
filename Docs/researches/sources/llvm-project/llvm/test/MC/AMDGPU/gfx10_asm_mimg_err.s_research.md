# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mimg_err.s

Source group: `group-006757-85f0c48b31df`
Grouped report: `Docs/researches/groups/group-006757-85f0c48b31df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_mimg_err.s`
- Purpose: negative counterpart to the MIMG encoding suite, asserting parser and validator diagnostics for malformed GFX10 image instructions.
- Important symbols/config: `not llvm-mc ... -mcpu=gfx1010`; `FileCheck --check-prefixes=NOGFX10`; recurring failure modes are `missing dim operand`, `invalid operand for instruction`, `invalid dim value`, `image data size does not match dmask, d16 and tfe`, and `image address size does not match dim and a16`.
- Dependencies: MIMG operand validation, dimension parser, data-width/vaddr-width checks, reserved operand handling (`null` not legal as `SRSRC`/`SSAMP`).
- Integration role: hardens the textual interface of AMDGPU image instructions by ensuring illegal resource operands, omitted `dim`, bad dmask/result-width combinations, and address-size mismatches fail with stable diagnostics.
- Risks: very high maintenance load because the file encodes many near-identical “missing dim operand” cases; diagnostics are sensitive to parser precedence, so backend refactors can change which error appears first.
- Study notes: the most informative failures are the width-consistency checks around `a16`, `tfe`, and `dmask`, because they expose the assembler’s internal model of how many VGPRs an instruction should consume or produce for each dimension/modifier combination.
