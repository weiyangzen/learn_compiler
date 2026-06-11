# Research: sources/llvm-project/llvm/test/MC/AArch64/directives-case_insensitive.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directives-case_insensitive.s`
Purpose: verifies many AArch64 directives are case-insensitive. Key directives include `.CPU`, `.ARCH_EXTENSION`, `.ARCH`, `.INST`, `.RELOC`, data directives, `.REQ/.UNREQ`, CFI directives, `.TLSDESCCALL`, `.LTORG`, and `.POOL`; integration is directive lexer normalization, with risk of partial uppercase support.
