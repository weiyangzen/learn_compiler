# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/merge-fdata/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/merge-fdata/BUILD.gn`
Builds `merge-fdata`, a small profile-merging tool. Notable configuration is Linux-only `-Wl,--emit-relocs` to satisfy a runtime meta test. Risk is test-coupled linker behavior and platform-specific reproducibility.
