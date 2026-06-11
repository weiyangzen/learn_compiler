# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1d.s`
Positive encoding/feature test for `ld1d` in x2/x4 list forms, register-offset addressing with `lsl #3`, and `mul vl` immediates. It verifies bytes, disassembly, and unknown behavior without support.

Integration role: exact-byte coverage for structured doubleword loads. Study note: the file pairs cleanly with `ld1b.s/ld1h.s/ld1w.s` to show how only the scale/opcode changes across widths.
