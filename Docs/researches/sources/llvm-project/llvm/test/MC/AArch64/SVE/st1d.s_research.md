# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d.s`
Main positive `st1d` test; it covers scalar-base, `mul vl`, and scalar+scalar `lsl #3` addressing for `.d` stores, with standard feature-gate and unknown-disassembly checks. It serves as the core encoding lock for 64-bit element stores, while diagnostics and SVE-only files carry most of the syntax edge cases.
