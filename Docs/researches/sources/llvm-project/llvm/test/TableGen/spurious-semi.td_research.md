# Research: sources/llvm-project/llvm/test/TableGen/spurious-semi.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/spurious-semi.td`
Purpose: checks recovery and messaging when class/def/multiclass bodies incorrectly end with an extra semicolon after `}`. Success path shows normal forms; `ERROR1` expects warnings/errors with “Semicolon ignored”. Risks/study notes: this is parser UX coverage rather than semantics, but it stabilizes a common authoring mistake.
