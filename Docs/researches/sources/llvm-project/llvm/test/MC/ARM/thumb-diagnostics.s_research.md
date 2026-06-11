# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-diagnostics.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-diagnostics.s`
Large negative-diagnostics suite for Thumb assembly parsing across several architecture levels. It covers operand class/range errors, register-list restrictions, branch ranges, IT-block rules, feature-gated instructions, load/store writeback hazards, bitfield widths, and many nuanced architecture-profile differences. This is a major UX/regression file for assembler diagnostics and a good study source for Thumb legality rules.
