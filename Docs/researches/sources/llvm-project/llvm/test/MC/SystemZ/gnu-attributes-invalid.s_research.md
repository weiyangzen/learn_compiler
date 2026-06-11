# Research: sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes-invalid.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/gnu-attributes-invalid.s`
- Purpose: negative parser test for `.gnu_attribute` handling on SystemZ.
- Important symbols/configuration: `not llvm-mc -triple s390x`; checks malformed syntax, unknown tag/value pairings, and trailing junk after a valid-looking directive.
- Dependencies: target-specific `.gnu_attribute` parser and exact diagnostic wording.
- Integration role: prevents silent acceptance of malformed attribute metadata that would affect ELF object annotations.
- Risks: only tests a single recognized tag space; diagnostic text changes can cause churn.
- Study notes: the file implies SystemZ only recognizes a constrained set of attribute tag/value combinations, not arbitrary GNU attributes.
