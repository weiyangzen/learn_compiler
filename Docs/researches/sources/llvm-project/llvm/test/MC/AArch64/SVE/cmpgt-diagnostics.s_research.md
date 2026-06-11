# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpgt-diagnostics.s`
Negative coverage for `cmpgt`, again checking restricted predicate range, zeroing-only predication, width agreement, immediate range `[-16,15]`, and movprfx unpredictability. No positive file is visible in the prompt, so this section’s study value is mostly in the operand-contract and exact diagnostic text it preserves.
