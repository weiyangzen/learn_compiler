# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-multi-epilog.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-multi-epilog.s`
Purpose: regression test that multiple consecutive epilogues are accepted and encoded without assertions.
Important symbols/configuration: function `multi_epilog` with two adjacent `.seh_startepilogue` blocks.
Dependencies/integration: checks unwind-info builder can represent separate epilogue scopes sharing the same opcode stream.
Risks/study notes: narrow assertion-prevention test; useful for edge cases in state-machine handling.
