# Research: sources/llvm-project/llvm/test/MC/Hexagon/ro-cc9.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/ro-cc9.s`
Negative test for paired control-register write `c9:8 = r1:0`, which should fail because `c9` is read-only. Integration role is validating pair-register semantic checks, not just single-register aliases. Risk is again low but pair handling can bypass single-register checks if buggy.
