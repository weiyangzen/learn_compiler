# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-varargs-validation.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-varargs-validation.td`
Negative validation suite for `llvm_vararg_ty`. It proves varargs cannot appear in returns and must be the final parameter type, across several malformed signatures. This is essential for sane intrinsic prototype lowering.
