# Research: sources/llvm-project/llvm/test/TableGen/nested-comment.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/nested-comment.td`
Purpose: lexer/parser smoke test for nested-looking comment text that must still parse correctly as a normal block comment. Visible implementation is minimal (`def X;` after a complicated comment); integration is strictly tokenization. Risks/study notes: protects against comment-state bugs where internal `/*`-like text could confuse termination.
