# Research: sources/llvm-project/llvm/test/TableGen/foreach-variable-range.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/foreach-variable-range.td`
Positive test for variable-backed inclusive ranges and multi-range sets in `foreach`. It uses `Constants.*` fields with many whitespace layouts plus `{a...b, c...d}` forms to prove parsing and expansion are insensitive to spacing. This file is the canonical range-syntax coverage.
