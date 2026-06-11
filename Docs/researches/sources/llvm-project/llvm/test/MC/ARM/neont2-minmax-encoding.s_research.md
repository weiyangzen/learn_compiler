# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-minmax-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-minmax-encoding.s`
Thumb-2 test for `vmax` and `vmin` across signed, unsigned, and float forms for both `d` and `q` registers, plus 2-operand syntax aliases where destination doubles as first source. It exercises varied register numbers to expose encoding field placement. Integration-wise this locks down a large but regular compare/select family; the main study value is seeing how type bits and operand aliasing interact.
