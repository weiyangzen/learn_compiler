# Research: sources/llvm-project/llvm/test/MC/Hexagon/tied-ops.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/tied-ops.s`
Negative test for invalid tied operand usage involving `sub(##_start, asl(r1,#1))`. It checks that the assembler rejects the operand combination rather than mis-encoding it, integrating as operand-constraint validation. Risk is sparse context; it is mainly a targeted regression pin.
