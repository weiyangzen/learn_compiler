# Research: sources/llvm-project/llvm/test/MC/AMDGPU/flat-global.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/flat-global.s`
Purpose: very large encoding and validation matrix for `global_*` memory instructions across GFX9 and GFX10, with VI used as a negative baseline. Important coverage spans load/store widths, signed offsets, `dlc` availability, `off` vs `s[base]` addressing, many atomic families including `_x2` and compare-swap return/non-return forms, plus D16 global memory ops. Dependencies are global-memory opcode tables, signed offset packing differences (`12-bit` vs `13-bit` diagnostics), cache-modifier support, operand-class checks, and generation-specific opcode renumbering. Integration role: this is the main ABI-level testbed for the `global_` instruction family and the split between GFX9 and GFX10 encodings. Risks/study notes: high churn risk because the file mixes parser, printer, validator, and encoder coverage; it is also a strong reference for how `global_*` and flat/global memory syntax differ by generation.
