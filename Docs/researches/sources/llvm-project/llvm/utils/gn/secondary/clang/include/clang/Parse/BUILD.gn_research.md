# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/Parse/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/include/clang/Parse/BUILD.gn`
Generates parser-facing attribute switch tables: `AttrParserStringSwitches` and `AttrSubMatchRulesParserStringSwitches`. It exists solely to feed the parser’s fast attribute dispatch. Study it as a small but critical bridge from `.td` metadata into parse-time logic.
