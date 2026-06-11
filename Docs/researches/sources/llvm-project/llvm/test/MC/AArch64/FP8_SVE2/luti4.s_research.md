# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4.s`
Positive coverage for `luti4` in byte mode with single-register tables and halfword mode with both single-register and consecutive two-register tables. The encoding cases intentionally hit wraparound-style printing like `{z31.h, z0.h}` to exercise list normalization. Integration role is MC regression for LUT4 operand encodings and canonical disassembly; risk is pretty-printer drift for consecutive lists.
