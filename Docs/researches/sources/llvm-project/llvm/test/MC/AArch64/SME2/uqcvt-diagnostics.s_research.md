# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvt-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvt-diagnostics.s`
Negative test for conversion instruction diagnostics, although the body uses `sqcvt` mnemonics despite the filename. It focuses on vector-list structural validation and element-width rejection: wrong list lengths, non-aligned starting registers, mismatched source element types, and an invalid destination suffix. This integrates with the assembler’s SVE/SME vector-list parser rather than opcode encoding. Study note: the expected text exposes two legal source-list families here, `{z?.s-z?.s}` lists of 2 or 4 depending on destination width.
