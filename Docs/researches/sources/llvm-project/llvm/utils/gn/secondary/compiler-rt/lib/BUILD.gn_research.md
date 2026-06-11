# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/BUILD.gn`
Aggregates runtime sublibraries such as builtins, CFI ignorelists, ASan, UBSan, profile, TSan, HWASan, and MSan based on OS/CPU. This is the main feature-selection switchboard for compiler-rt GN builds. Risk is configuration skew across targets because many branches are platform-specific.
