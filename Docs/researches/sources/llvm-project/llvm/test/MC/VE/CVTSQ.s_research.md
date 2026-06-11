# Research: sources/llvm-project/llvm/test/MC/VE/CVTSQ.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CVTSQ.s`
Covers `cvt.s.q` from quad/integer-like source to single. Role is preserving parser support for the `q` source-type suffix. Risk is mostly accidental alias collisions with nearby conversion mnemonics.
