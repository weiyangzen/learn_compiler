# Research: sources/llvm-project/llvm/test/MC/Hexagon/directive-attribute.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/directive-attribute.s`
Purpose: positive `.attribute` emission test, checking the `.hexagon.attributes` payload via `llvm-readelf -A`. Important tags are arch, cabac, hvx_arch, and hvx_qfloat; risk is malformed attribute-section encoding.
