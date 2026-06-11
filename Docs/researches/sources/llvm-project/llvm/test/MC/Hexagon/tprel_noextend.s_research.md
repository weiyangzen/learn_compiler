# Research: sources/llvm-project/llvm/test/MC/Hexagon/tprel_noextend.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/tprel_noextend.s`
Ensures `#undefined@TPREL` and `#undefined@DTPREL` immediate forms do not force `immext`. It integrates as a relocation/immediate lowering regression where TLS locals should fit the non-extended form. Risk is subtle because the absence of output (`CHECK-NOT: immext`) is the whole contract.
