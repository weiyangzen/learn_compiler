# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-doc/tool/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-doc/tool/BUILD.gn`
Builds `clang-doc` and copies HTML/MD mustache/CSS/JS assets into `share/clang-doc`. The separate `assets` and `md_assets` copy targets are important runtime packaging, not just build-time decoration. Risk is asset-install drift: the executable may build fine while packaged output breaks.
