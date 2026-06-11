# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/StaticAnalyzer/Checkers/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/StaticAnalyzer/Checkers/BUILD.gn`
Generates static-analyzer checker registration metadata with `-gen-clang-sa-checkers`. This is a codegen root for analyzer checker discovery. Risk is build-layer coupling, since even `clang/lib/Driver` notes dependence on this generated output.
