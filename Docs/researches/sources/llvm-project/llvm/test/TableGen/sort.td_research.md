# Research: sources/llvm-project/llvm/test/TableGen/sort.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/sort.td`
Purpose: tests `!sort` on strings, ints, and records keyed by string/int expressions, plus failure cases. Important symbols are `Thing`, `Things`, records `idempotent`, `key_expr`, `sorted`, and error modes for non-list input and unsupported key type. Risks/study notes: the file documents stable-sort behavior and that the key expression must resolve to `int` or `string`, not a record.
