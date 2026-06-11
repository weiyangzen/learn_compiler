# Research: sources/llvm-project/llvm/test/MC/VE/ATMAM.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/ATMAM.s`
Covers atomic memory op `atmam` forms with base+offset memory and plain immediate/address-selector forms (`8192`, `0/1/2`). Role is validating opcode selection and the small control/immediate field in the low bytes. Risk/study note: this pins syntax/encoding, not memory-order semantics.
