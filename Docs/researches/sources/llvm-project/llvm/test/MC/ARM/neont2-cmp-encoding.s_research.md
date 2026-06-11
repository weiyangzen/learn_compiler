# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-cmp-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-cmp-encoding.s`
Despite the filename, the visible content tests `vcvt` conversion encodings, not comparisons. It covers int/float conversions, fixed-point immediate forms (`#1`), and `d`/`q` register variants in Thumb mode. The mismatch itself is the main study note: treat this as a naming anomaly or copy/move artifact, and be careful when searching by filename alone.
