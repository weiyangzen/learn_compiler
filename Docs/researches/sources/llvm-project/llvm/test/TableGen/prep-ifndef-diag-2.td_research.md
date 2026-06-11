# Research: sources/llvm-project/llvm/test/TableGen/prep-ifndef-diag-2.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/prep-ifndef-diag-2.td`
Purpose: verifies `#ifndef` rejects trailing non-comment tokens after the macro name. The malformed input is `#ifndef MACRO 42`. Risks/study notes: keeps `#ifndef` syntax aligned with the other directive parsers.
