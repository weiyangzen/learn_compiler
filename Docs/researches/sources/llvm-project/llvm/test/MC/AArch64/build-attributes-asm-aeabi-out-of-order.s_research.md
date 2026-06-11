# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-out-of-order.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-out-of-order.s`
Purpose: tests repeated switching among public subsections and out-of-order attribute insertion. Important behavior is subsection reopening by full header and accumulation of tags into stable serialized sections; integration is assembler state management, and risk is duplicate subsection creation or ordering bugs.
