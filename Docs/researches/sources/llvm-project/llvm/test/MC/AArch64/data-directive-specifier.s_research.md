# Research: sources/llvm-project/llvm/test/MC/AArch64/data-directive-specifier.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/data-directive-specifier.s`
Purpose: tests relocation specifiers usable inside data directives. Important forms are `%pltpcrel`, `%gotpcrel`, and `%funcinit` in `.word`/`.quad`, plus negative cases for wrong directives or non-relocatable expressions; integration is directive-expression parsing and ELF relocation emission, with risk around context-sensitive acceptance rules.
