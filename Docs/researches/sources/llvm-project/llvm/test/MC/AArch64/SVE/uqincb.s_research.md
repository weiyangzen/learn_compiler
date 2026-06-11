# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincb.s`
Positive encoding/disassembly test for scalar `uqincb` in `x0`/`w0` forms with aliases and full pattern enumeration. Dependencies are identical to other scalar SVE MC tests; study the opcode-family shift from `uqdecb` to `uqincb` while keeping the pattern/immediate field layout.
