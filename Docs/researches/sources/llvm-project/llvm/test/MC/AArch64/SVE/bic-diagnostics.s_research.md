# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bic-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bic-diagnostics.s`
Negative test for `bic`, paralleling `and-diagnostics.s`: logical-immediate encodability, tied-destination requirements, width agreement, predicate range, `.b`-only predicate operands, zeroing-only predicate-result behavior, and movprfx restrictions. It ensures the complement-style aliases do not weaken validation compared with `and`.
