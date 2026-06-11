# Research: sources/llvm-project/llvm/test/MC/ELF/subsection-if.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/subsection-if.s`
Purpose: tests subsection layout interaction with `.org`, especially when labels remain in one fragment versus when alignment splits them. The `ERR` path proves non-absolute `.org` expressions must fail; integration role is fragment/layout correctness, with risk around hidden section-fragment dependencies.
