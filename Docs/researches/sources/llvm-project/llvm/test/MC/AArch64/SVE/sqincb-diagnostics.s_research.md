# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqincb-diagnostics.s`
Negative `sqincb` test; it is the increment analogue of `sqdecb-diagnostics.s`, enforcing destination class, `x/w` matching, multiplier range, and pattern validation. This file shows the increment/decrement parser is structurally shared with opcode-specific bytes.
