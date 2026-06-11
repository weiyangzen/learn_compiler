# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align-labels.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-prefix-align-labels.s`
Purpose: checks alignment-NOP insertion for 8-byte prefixed instructions (`paddi`) relative to nearby labels. Important symbols are labels `1:`, `2:`, `3:`; the key invariant is that the inserted `nop` lands after `1:` but before the same-line `2:` label so branch targets remain stable (`1f` -> `0x3c`, `2f` -> `0x40`). Integration role: guards MC fragment/layout logic for Power10-style prefixed instructions. Risk/study note: same-line label/instruction placement is the tricky edge case.
