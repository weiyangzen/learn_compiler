# Research: sources/llvm-project/llvm/test/MC/AVR/inst-cbi.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-cbi.s`
Purpose: verifies `cbi` encoding over IO addresses and bit positions, plus symbolic-address expression `bar-2`. Integration role is immediate bitfield encoding and partial relocation/expression acceptance. Study note: unlike many files, the symbolic case is only asserted at encoding time, not as a relocation kind.
