# Research: sources/llvm-project/llvm/test/MC/Hexagon/labels.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/labels.s`
Parser/printer test for edge-case label names and label-plus-instruction syntax. Important cases are labels named like registers (`r1:`), numeric local labels (`1:` with `1b`), and a packeted loop label ending in `: endloop0`; it integrates as syntax robustness coverage. Risk is ambiguity between label and register tokens, which is exactly what the file guards against.
