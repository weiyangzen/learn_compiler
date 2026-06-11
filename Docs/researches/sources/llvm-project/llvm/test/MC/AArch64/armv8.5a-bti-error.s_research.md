# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-bti-error.s`
Negative operand test for `bti`. It rejects invalid operand spellings like `cj`, bare `a`, and register operands, ensuring only the supported landing-pad classes are parsed. This complements the positive alias/hint-space test.
