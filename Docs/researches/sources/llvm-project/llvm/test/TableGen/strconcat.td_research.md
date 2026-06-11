# Research: sources/llvm-project/llvm/test/TableGen/strconcat.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/strconcat.td`
Purpose: validates `!strconcat` with two and multiple arguments, plus adjacent string literal concatenation. Important symbols are class `Y` and `def Z : Y<"fu">;`. Risks/study notes: explicitly states that multi-arg `!strconcat` is equivalent to nested calls and that plain string literals concatenate lexically like C.
