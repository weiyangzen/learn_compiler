# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-query/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-query/BUILD.gn`
Builds `clangQuery`, the query engine/parser library for matcher-based interactive AST exploration. The main deps are AST matchers, dynamic matchers, frontend, serialization, `LineEditor`, and `Support`. Risk is tight coupling between parser behavior and matcher registry evolution.
