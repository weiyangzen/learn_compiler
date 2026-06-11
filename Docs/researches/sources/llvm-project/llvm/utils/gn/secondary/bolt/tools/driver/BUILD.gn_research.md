# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/driver/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/driver/BUILD.gn`
Builds `llvm-bolt` and symlink/copy aliases `perf2bolt` and `llvm-boltdiff`. Core deps are `Profile`, `Rewrite`, `Utils`, target config generation, and LLVM target registries. This is the main BOLT CLI entry; risk is alias/driver behavior diverging from upstream packaging expectations.
