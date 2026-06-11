# Research: sources/llvm-project/llvm/test/TableGen/prep-diag12.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/prep-diag12.td`
Purpose: parent file for the `prep-diag12-include.inc` unmatched-control case. It mirrors diag11 structure and checks the same EOF/latest-control diagnostics. Risks/study notes: confirms the control stack remains valid when the include ends inside an `#else` branch.
