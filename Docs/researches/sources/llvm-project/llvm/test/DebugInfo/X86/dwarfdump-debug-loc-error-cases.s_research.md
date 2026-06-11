# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases.s`
Purpose: table-driven negative test for legacy `.debug_loc` parsing under several truncation modes plus one unknown-register case. `--defsym CASEn=0` selects progressively longer malformed fragments; a minimal `.debug_info` CU supplies address size. Dependencies are old location-list parser and expression decoder. Risk/study note: the single-file matrix keeps many EOF/size bugs covered without separate fixtures.
