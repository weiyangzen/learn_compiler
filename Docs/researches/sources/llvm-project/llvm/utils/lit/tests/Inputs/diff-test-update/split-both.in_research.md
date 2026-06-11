# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/split-both.in

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update/split-both.in`
Fixture where both compared files come from `split-file` sections and both are intentionally wrong (`expected` says `FOO`, output says `BAR`, runtime output says `baz`). It exercises ambiguity when both diff operands are managed split fragments.
