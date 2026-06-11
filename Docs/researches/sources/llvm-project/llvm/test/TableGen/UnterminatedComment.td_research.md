# Research: sources/llvm-project/llvm/test/TableGen/UnterminatedComment.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/UnterminatedComment.td`
Lexer negative test for unterminated nested comment syntax. It defines one record and then leaves a broken block comment to ensure tblgen fails cleanly. Role is parser robustness.
