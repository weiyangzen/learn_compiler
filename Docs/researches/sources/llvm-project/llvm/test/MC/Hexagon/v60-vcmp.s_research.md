# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-vcmp.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vcmp.s`
HVX predicate compare-accumulate test for `vcmp.eq/gt` over multiple element widths and predicate combine operators `&=`, `|=`, `^=`. It depends on Q-register semantics and integrates as compare-to-predicate encoding coverage. Risk is repetitive structure obscuring width/signedness differences; study by operator and element type.
