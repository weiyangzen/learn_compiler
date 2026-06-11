# Research: sources/llvm-project/llvm/test/MC/ELF/symbol-names.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/symbol-names.s`
Purpose: stresses ELF symbol-name parsing/printing with `?`, quotes, and backslashes. Dependencies are `llvm-mc` and `llvm-objdump`; integration role is symbol lexer plus relocation display, with risk around escaping semantics and extension-only identifiers.
