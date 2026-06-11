# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/ld64-workaround.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/ld64-workaround.s`
Purpose: verifies LLVM no longer applies an old arm64 Darwin relocation workaround for pre-2015 `ld64`, and now emits normal local unsigned relocations. Symbols/sections `Lcfstring`, `Llit4`, `Llit8`, `Llit16` are referenced from `__DATA,__data` and are expected to produce `ARM64_RELOC_UNSIGNED` entries against either a symbol or a section. Integration role: anchors current Mach-O relocation behavior to match x86-64-style expectations; risk is accidental reintroduction of historical compatibility hacks.
