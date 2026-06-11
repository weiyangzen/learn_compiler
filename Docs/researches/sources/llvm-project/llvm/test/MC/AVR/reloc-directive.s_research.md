# Research: sources/llvm-project/llvm/test/MC/AVR/reloc-directive.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/reloc-directive.s`
Positive `.reloc` test covering named AVR relocations and BFD aliases, then verifying emitted `.rela.text` entries with `llvm-readobj`. Important symbols/configuration are `.text`, `.data`, `foo`, and relocation name normalization; risk is mismatch between parser names and object-emitter relocation codes.
