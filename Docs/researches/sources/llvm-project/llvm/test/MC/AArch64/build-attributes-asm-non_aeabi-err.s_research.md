# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-non_aeabi-err.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-non_aeabi-err.s`
Purpose: negative tests for private/nonstandard subsections. Important cases are optionality/type mismatch on subsection redeclaration, NTBS-vs-ULEB128 value mismatches, and the rule that nonpublic tags must be unsigned integers; integration is generic build-attribute subsection bookkeeping, with risk in distinguishing public-vs-private tag syntax.
