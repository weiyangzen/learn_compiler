# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqadd-diagnostics.s`
Large negative test for `sqadd`; it covers bad registers, bad vector kind qualifiers, width mismatches, immediate encoding constraints by element size, and both predicated/unpredicated `movprfx` hazards for immediate and register forms. This file is especially valuable because it documents the immediate encoding model: `.b` allows only `[0,255]`, wider types also allow `lsl #8` / multiples of 256 up to 65280.
