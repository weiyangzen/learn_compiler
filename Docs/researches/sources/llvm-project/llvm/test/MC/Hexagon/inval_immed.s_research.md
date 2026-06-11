# Research: sources/llvm-project/llvm/test/MC/Hexagon/inval_immed.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/inval_immed.s`
Negative parser test ensuring `mpyi` rejects an invalid immediate token `#m9`. It depends on `not llvm-mc` and stderr `FileCheck`, integrating as operand-validation coverage rather than encoding coverage. Risk is narrow scope, but it is useful as a sentinel for malformed immediate parsing.
