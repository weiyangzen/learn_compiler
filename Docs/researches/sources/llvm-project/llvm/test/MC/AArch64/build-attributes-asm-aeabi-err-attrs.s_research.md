# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-err-attrs.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-err-attrs.s`
Purpose: negative coverage for `.aeabi_attribute` parsing and subsection/type validation. Important cases are “no active subsection,” wrong public-tag-to-subsection mapping, NTBS-vs-ULEB128 mismatches, and syntax errors; integration is the AArch64 assembler directive parser, and study notes are the precise user-facing diagnostics and token locations.
