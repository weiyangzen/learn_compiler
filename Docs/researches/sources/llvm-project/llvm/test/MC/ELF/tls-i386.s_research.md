# Research: sources/llvm-project/llvm/test/MC/ELF/tls-i386.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/tls-i386.s`
Purpose: checks that all i386 TLS relocation syntaxes mark referenced symbols as `STT_TLS`. It is a symbol-classification test over many TLS modifiers, with risk around missing TLS type propagation on some relocation spellings.
