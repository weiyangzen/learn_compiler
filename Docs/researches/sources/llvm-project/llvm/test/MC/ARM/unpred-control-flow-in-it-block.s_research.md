# Research: sources/llvm-project/llvm/test/MC/ARM/unpred-control-flow-in-it-block.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/unpred-control-flow-in-it-block.s`
Purpose: verifies MC rejects instructions that write `pc` or otherwise cause control flow when placed inside an IT block and not in the last slot. Important coverage includes `add pc`, `b*`, `bl*`, `bx`, `ldm ... pc`, `ldr pc`, `mov pc`, `pop {..,pc}`, `tbb`, and `tbh`. Study note: this is semantic UNPREDICTABLE enforcement, not generic predication parsing.
