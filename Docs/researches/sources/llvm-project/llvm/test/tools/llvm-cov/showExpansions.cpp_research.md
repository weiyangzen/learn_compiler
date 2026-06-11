# Research: sources/llvm-project/llvm/test/tools/llvm-cov/showExpansions.cpp

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/showExpansions.cpp`
- Purpose/role: Tests macro expansion reporting in `llvm-cov show -dump -show-expansions` and JSON export suppression via `-skip-expansions`.
- Key content: Nested macros `DO_SOMETHING_ELSE`, `ANOTHER_THING`, and `DO_SOMETHING(x)` create multiple expansion sites; FileCheck uses `CHECK-DAG` with line-relative offsets.
- Risks/study notes: Expansion coordinates are the real contract here, not runtime logic. Useful for understanding how coverage tracks nested macro expansions and how export schema omits `"expansions"` when requested.
