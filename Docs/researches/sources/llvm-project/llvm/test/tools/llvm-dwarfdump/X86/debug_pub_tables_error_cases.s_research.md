# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_pub_tables_error_cases.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_pub_tables_error_cases.s`
- Purpose/role: exhaustive parser-error test for pubnames/pubtypes/gnu-pubnames/gnu-pubtypes tables, mostly centered on `.debug_gnu_pubnames`.
- Key points: it covers incomplete headers, truncated tuple offsets, missing terminators, unterminated strings, early terminators with trailing garbage, and too-short trailing section remnants. Good study file for the shared public-name-table parser and its recovery behavior.
