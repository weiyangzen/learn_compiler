# Research: sources/llvm-project/llvm/test/MC/ELF/strtab-suffix-opt.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/strtab-suffix-opt.s`
Purpose: checks string-table suffix sharing by comparing symbol-name offsets (`foobar`, `foo`, `bar`). It exercises ELF string table optimization rather than instruction semantics; risk is changed string deduplication affecting stable offsets or size.
