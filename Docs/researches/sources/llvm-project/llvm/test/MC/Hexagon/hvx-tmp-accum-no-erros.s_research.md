# Research: sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum-no-erros.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/hvx-tmp-accum-no-erros.s`
Purpose: positive tests showing `.tmp` loads may coexist with accumulations or other uses when the accumulated destination is different. This narrows the constraint enforced by the next negative test.
