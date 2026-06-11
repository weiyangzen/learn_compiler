# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmul-diagnostics.s`
- Extensive negative test for `fmul` covering three assembler shapes: immediate predicated form, predicated vector form, and indexed-lane form.
- Key rules: immediate form only accepts `0.5` or `2.0`; indexed-lane form enforces restricted Z-register ranges and lane bounds; predicated form requires tied destination/first source, legal widths, and `p0..p7`; plain vector or indexed forms are incompatible with prior `movprfx`.
- This is one of the richer study files because it shows how one mnemonic maps to multiple operand grammars with different semantic restrictions.
