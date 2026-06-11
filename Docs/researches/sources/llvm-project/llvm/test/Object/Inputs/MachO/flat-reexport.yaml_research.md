# Research: sources/llvm-project/llvm/test/Object/Inputs/MachO/flat-reexport.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/MachO/flat-reexport.yaml`
Purpose: fixture for a flat-namespace reexported symbol case in a Mach-O dylib. Important symbols/config are exported `_sym1`, reexported `_fputc`, `LC_DYLD_INFO_ONLY` export trie contents, and the `flags: 0x108004` flat-namespace style image attributes. Risk/study note: reexport semantics depend on export-trie flags rather than code content, so parser/printer bugs tend to be metadata-only.
