# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases.s`
Purpose: negative matrix for DWARFv5 `.debug_loclists` truncation/malformed data. CASE1-6 progressively omit operands or truncate the location expression/ULEB sizes; CASE7 uses unsupported LLE kind `0x47`. Dependency is new loclists parser, especially LEB and expression-size validation. Risk: malformed loclists are easy crash vectors because table headers and per-entry payload sizes are mixed encodings.
