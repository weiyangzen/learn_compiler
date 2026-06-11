# Research: sources/llvm-project/llvm/test/tools/obj2yaml/MachO/simple-exporttrie.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/simple-exporttrie.yaml`
Purpose: validates round-trip of a simple Mach-O export trie and cross-checks with `llvm-nm --dyldinfo-only`. Important symbols/config: `LinkEditData.ExportTrie` root node plus one child `_foo` at `0x3FB0`, matching `LC_DYLD_INFO_ONLY` export range and symbol/string tables. Integration role: tests structured `LinkEditData` emission rather than opaque `__LINKEDIT` bytes. Risk/study note: even simple tries depend on correct node offsets and terminal sizes, so off-by-one encoding bugs would surface here.
