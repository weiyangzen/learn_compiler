# Research: sources/llvm-project/llvm/test/MC/Hexagon/relaxed_newvalue.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/relaxed_newvalue.s`
Checks that instruction relaxation does not break new-value producer tracking. The packet computes `r18 = add(r2, #-6)` and then uses `r18.new` in a compare-jump, with expected `immext` emission before the jump; it integrates at the interaction point of relaxation and new-value analysis. Risk is cross-pass coupling, which is why this regression is valuable.
