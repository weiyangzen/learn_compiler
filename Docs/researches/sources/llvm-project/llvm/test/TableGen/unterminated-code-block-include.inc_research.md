# Research: sources/llvm-project/llvm/test/TableGen/unterminated-code-block-include.inc

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/unterminated-code-block-include.inc`
Purpose: include fragment that starts a `[{ ...` code block in a template argument and never closes it. Important symbol is `def foo : test<[{ hello world!`. Risks/study notes: analogous to the comment case, but for TableGen code blocks.
