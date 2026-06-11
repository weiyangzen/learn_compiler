# Research: sources/llvm-project/llvm/test/TableGen/unterminated-code-block.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/unterminated-code-block.td`
Purpose: parent file for the unterminated code-block diagnostic. It includes the malformed fragment and attempts to close the code block in the parent, which should still error. Risks/study notes: confirms code block lexing also cannot span includes.
