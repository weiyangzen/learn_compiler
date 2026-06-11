# Research: sources/llvm-project/llvm/test/TableGen/unterminated-c-comment.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/unterminated-c-comment.td`
Purpose: top-level test that including the previous fragment and then closing the comment in the parent file now reports `unterminated comment`. Integration is lexer/include interaction. Risks/study notes: explicitly rejects older permissive behavior where comments could span files.
