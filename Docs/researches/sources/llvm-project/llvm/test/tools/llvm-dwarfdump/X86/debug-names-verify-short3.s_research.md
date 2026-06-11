# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short3.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short3.s`
- Purpose/role: negative test for a contribution whose header is readable but whose abbreviation-table payload is truncated.
- Key points: the abbrev section starts with code+tag only, so verification reports the section is too small to read abbreviations. Study this beside `abbrev-short` for parser vs verifier layer differences.
