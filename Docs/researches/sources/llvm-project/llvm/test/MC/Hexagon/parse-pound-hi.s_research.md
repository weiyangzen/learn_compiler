# Research: sources/llvm-project/llvm/test/MC/Hexagon/parse-pound-hi.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/parse-pound-hi.s`
Parser/encoder test for `#HI/#LO` and case variants in GP-relative operands and literal split-immediates. It exercises symbol-like tokens (`#HI`, `#lo_x`), functional forms `#HI(0x405000)` / `#LO(...)`, and a packet using `r19.h = #HI(-559030611)` with `.new`; integration role is macro-like immediate parsing coverage. Risk is syntax surface area and case/spacing sensitivity; study by separating name-like tokens from function-call forms.
