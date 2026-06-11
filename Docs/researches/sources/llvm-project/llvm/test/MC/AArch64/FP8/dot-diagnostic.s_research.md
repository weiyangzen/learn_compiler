# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/dot-diagnostic.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/dot-diagnostic.s`
Purpose: negative diagnostics for FP8 `fdot` vector and indexed forms. Important error classes are wrong element sizes, invalid vector qualifiers, restricted indexed source register range (`v0`-`v15`), and out-of-range lane indices for 2-byte and 4-byte lane forms. Dependencies/integration: `llvm-mc -mattr=+fp8dot2,+fp8dot4`. Risks/study notes: documents the operand-shape contract more explicitly than the positive file.
