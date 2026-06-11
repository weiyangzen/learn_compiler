# Research: sources/llvm-project/llvm/test/MC/VE/LHM.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/LHM.s`
Checks `lhm.{l,w,h,b}` load-halfword/byte family with memory operands and some canonical disassembly normalization (`lhm.b %s20, %s11`). Dependencies are load-width opcode tables and address syntax. Study note: empty `()` form and bare `%s11` form illustrate disassembler canonical choices.
