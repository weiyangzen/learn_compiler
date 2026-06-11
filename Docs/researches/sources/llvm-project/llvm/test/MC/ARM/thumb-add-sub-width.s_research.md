# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-add-sub-width.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-add-sub-width.s`
Thumb instruction-width selection test for `add`/`adds`/`sub`/`subs` under v6-M and v7-M, including conditional forms inside an IT block. It demonstrates which forms choose 16-bit encodings vs widened `.w` encodings and how two-operand syntax biases the preferred encoding. This is a useful study file for the assembler’s width-selection heuristics.
