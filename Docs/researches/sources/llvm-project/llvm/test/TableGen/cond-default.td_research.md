# Research: sources/llvm-project/llvm/test/TableGen/cond-default.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cond-default.td`
Negative test for `!cond` without a true branch. `Zero : C<0>` must fail because neither condition matches and there is no default arm. It guards complete-coverage diagnostics for conditional expressions.
