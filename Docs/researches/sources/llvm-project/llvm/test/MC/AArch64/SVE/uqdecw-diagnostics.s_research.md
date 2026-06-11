# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecw-diagnostics.s`
Negative test for `uqdecw`, covering invalid scalar/vector destinations, extra operands, bad `mul` immediates, invalid pattern operands, and predicated-MOVPRFX hazards. It depends on exact diagnostic categories like `invalid element width` vs `invalid operand`, which makes it useful for parser regression detection.
