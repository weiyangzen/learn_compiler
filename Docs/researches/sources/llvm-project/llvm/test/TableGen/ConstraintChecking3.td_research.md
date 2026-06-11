# Research: sources/llvm-project/llvm/test/TableGen/ConstraintChecking3.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking3.td`
Purpose: checks that tie constraints require whitespace around `=`. `"$dest1=$dest2"` must be rejected as unrecognized. Role: locks down the tokenizer/grammar boundary.
