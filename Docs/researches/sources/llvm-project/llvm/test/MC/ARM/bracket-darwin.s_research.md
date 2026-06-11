# Research: sources/llvm-project/llvm/test/MC/ARM/bracket-darwin.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bracket-darwin.s`
- Purpose: negative parser test for bracket-expression syntax on Darwin ARM.
- Important symbols/config: `not llvm-mc -triple arm-apple-darwin`; single directive `.byte [4-3]`; expects `brackets expression not supported on this target`.
- Dependencies/integration: tests target-specific expression parsing policy, not instruction encoding.
- Risks/study notes: this pairs with `bracket-exprs.s`; together they show bracket syntax is accepted on generic ELF-ish targets but intentionally rejected on Darwin.
