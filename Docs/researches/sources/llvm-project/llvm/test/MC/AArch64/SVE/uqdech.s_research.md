# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdech.s`
Encoding/disassembly test for `uqdech` across scalar and `z0.h` vector destinations. It verifies alias collapsing, full pattern coverage, feature gating, unknown disassembly without SVE, and safe unpredicated MOVPRFX pairing; study the byte deltas versus `uqdecb/uqdecd/uqdecw`.
