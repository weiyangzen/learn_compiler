# Research: sources/llvm-project/llvm/unittests/Frontend/OpenACCTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/OpenACCTest.cpp`
- Purpose: tests OpenACC helper tables for directive/clauses name lookup and clause-per-directive legality checks.
- Important symbols: generated enum values from `ACC.h.inc`; `getOpenACCDirectiveKind/Name`, `getOpenACCClauseKind/Name`, `isAllowedClauseForDirective`; helper `expectAllowedClauses`; `AllClauses` exhaustiveness list.
- Dependencies: `ACC.h.inc`, `ArrayRef`, `SmallSet`, `SmallVector`, `gtest`.
- Integration role: validates the generated OpenACC metadata layer used by parsers/semantic checks to map strings to enums and authorize clause placement by version.
- Risks: `AllClauses` must stay synchronized with generated enums or coverage becomes incomplete; version handling is lightly sampled here (`3` and one invalid `0` case).
- Study notes: the final `AllowedClause` test doubles as a compact specification table for OpenACC 3.x clause applicability.
