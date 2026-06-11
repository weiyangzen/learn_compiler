# Research: sources/llvm-project/llvm/test/TableGen/ListSlices-fail.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/ListSlices-fail.td`
Purpose: negative test matrix for list-slice syntax and typing errors. Important symbols are shared `defvar`s (`list_int`, `list_str`, `str`, `und`) and conditional blocks `ERR0`..`ERRA`; dependency is preprocessor-style `-D` flags and parser diagnostics. Integration role: validates precise failures for malformed slice syntax, wrong slice operand types, invalid ranges, and non-list indexing. Risk/study note: line-specific diagnostic text is the actual contract here.
