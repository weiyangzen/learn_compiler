# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-none.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-none.s`
Purpose: tests the “all zero/default” public AEABI attribute case. It depends on the two standard AEABI subsections with all tags zero, and integrates with `.ARM.attributes` emission; study note is whether zero-valued required/optional subsections are still materialized exactly as expected.
