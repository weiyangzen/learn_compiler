# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-table-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-table-encoding.s`
Thumb-2 table-lookup test for `vtbl.8` and table-extend `vtbx.8` with 1- through 4-register tables. It covers the brace-list syntax `{d16, d17, ...}` and the source index register varying independently of the table length. Integration-wise it validates one of the more specialized NEON syntaxes where list length directly changes encoding.
