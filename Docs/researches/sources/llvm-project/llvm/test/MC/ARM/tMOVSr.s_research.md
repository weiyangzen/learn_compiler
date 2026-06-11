# Research: sources/llvm-project/llvm/test/MC/ARM/tMOVSr.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/tMOVSr.s`
Assertion-enabled Thumbv8 test ensuring `movs r2, r3` selects the narrow 16-bit encoding. The entire purpose is encoded in the comment and single `CHECK` line. Integration role is instruction selection preference, not just legality.
