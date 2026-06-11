# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.h`
- Purpose: declares Wasm MC asm info and the `Specifier` enum used in MC expressions/relocations.
- Important symbols: `WebAssemblyMCAsmInfo`, `WebAssembly::Specifier` values like `S_FUNCINDEX`, `S_GOT`, `S_MBREL`, `S_TBREL`, `S_TLSREL`, `S_TYPEINDEX`.
- Integration/risk/study notes: these specifiers are consumed by asm printing, code emission, and relocation selection.
