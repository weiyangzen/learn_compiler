# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-vld-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-vld-encoding.s`
Thumb-2 NEON load-structure test covering `vld1`-`vld4`, lane loads, aligned and unaligned forms, and writeback for strided register patterns. It mirrors the ARM-mode `vld` space but in Thumb encodings, with heavy dependence on alignment specifiers and alternating register lists like `{d16, d18, d20}`. Its role is broad parser/encoder coverage for complex structured loads; main risk is the interaction of alignment, list shape, and Thumb opcode layout.
