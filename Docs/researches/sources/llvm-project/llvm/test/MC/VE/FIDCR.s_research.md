# Research: sources/llvm-project/llvm/test/MC/VE/FIDCR.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/FIDCR.s`
Checks `fidcr` with register or immediate source and small control values `0/3/7`. Role is validating packing of a control/immediate field alongside normal operands. Risk is limited but this kind of file catches off-by-one control-field shifts.
