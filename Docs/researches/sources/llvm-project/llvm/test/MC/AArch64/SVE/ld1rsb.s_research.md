# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb.s`
Purpose: positive encode/decode coverage for `ld1rsb` into `.h/.s/.d` vectors with optional immediate offsets. Important symbols: width-specific encodings showing sign-extension variant selection. Integration role: regression guard for signed replicated byte scalar loads. Risks/study notes: compare with `ld1rb.s` to see how signedness affects opcode fields and allowed widths.
