# Research: sources/llvm-project/llvm/test/tools/llvm-lib/Inputs/abc.s

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lib/Inputs/abc.s`
Purpose: assembly fixture exporting three globals, `c`, `a`, and `b`, in non-sorted source order. Important symbols are the labels themselves; there is no body content. Integration role: useful for archive/member ordering or symbol enumeration tests where lexical order versus input order matters. Risk/study note: because it is tiny and bodyless, it isolates symbol-table behavior cleanly.
