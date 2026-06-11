# Research: sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-diff-relocs.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-diff-relocs.s`
Purpose: negative coverage for unsupported x86_64 subtraction relocations involving undefined symbols or bare `.quad _foo - _bar`. The diagnostics distinguish generic unsupported subtraction from the stricter “symbol can not be undefined” cases. Study note: this documents expression classes that Mach-O x86_64 relocation format cannot encode.
