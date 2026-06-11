# Research: sources/llvm-project/llvm/test/TableGen/string_ops.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/string_ops.td`
Purpose: tests case-conversion builtins `!tolower` and `!toupper`. Important symbols are `ToLower`, `ToUpper`, and six simple defs verifying mixed-case normalization. Risks/study notes: narrow evaluator coverage, but good canonical examples for string builtins.
