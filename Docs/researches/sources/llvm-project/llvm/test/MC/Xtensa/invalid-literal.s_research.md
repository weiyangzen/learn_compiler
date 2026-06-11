# Research: sources/llvm-project/llvm/test/MC/Xtensa/invalid-literal.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/invalid-literal.s`
This negative test validates Xtensa `.literal` directive syntax: missing comma, non-symbol label, and missing literal value. Integration role is parser diagnostics for a target-specific directive used heavily by Xtensa constant materialization. Risk is low but user-facing, since literal-pool syntax errors should be precise.
