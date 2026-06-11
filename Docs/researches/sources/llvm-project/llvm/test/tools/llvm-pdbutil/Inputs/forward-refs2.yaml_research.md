# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs2.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs2.yaml`
Same pattern as `forward-refs1.yaml`, but for `Bar` with field `b`. Its purpose is to provide a second forward-ref case so tests can compare/merge independent UDT definitions. Main risk is again the hand-maintained type-index graph and strict unique-name matching.
