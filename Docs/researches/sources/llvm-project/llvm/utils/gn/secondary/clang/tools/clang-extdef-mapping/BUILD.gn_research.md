# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-extdef-mapping/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/tools/clang-extdef-mapping/BUILD.gn`
Builds `clang-extdef-mapping`, a cross-TU/indexing utility. The deps on `CrossTU`, `Index`, and all target asm parsers/descriptors suggest it maps external definitions with target-aware parsing. Risk is subtle dependence on full target registry initialization.
