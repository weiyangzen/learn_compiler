# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-abbrev-duplicate.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-abbrev-duplicate.s`
- Purpose/role: negative verifier test for duplicate abbreviation codes inside a `.debug_names` abbreviation table.
- Key points: `.debug_info` itself is valid; only the name-index abbrev table repeats abbrev code `46`. This isolates verifier logic specific to name-index abbrev uniqueness.
