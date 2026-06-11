# Research: sources/perfetto/src/trace_processor/sqlite/sql_source_unittest.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sql_source_unittest.cc`
- Purpose: exercises traceback formatting, substring semantics, full rewrites, nested rewrites, re-rewrites, and rewrite/substr interactions.
- Important coverage: factories, `Substr`, `RewriteAllIgnoreExisting`, plain `Rewriter`, nested rewrite trees, partial substring extraction through nested rewrites, and subsequent rewriting of already-rewritten SQL.
- Dependencies: `SqlSource` and `gtest/gmock`.
- Integration role: acts as executable specification for error-frame text formatting and for offset propagation across transformations.
- Risks covered: nested tracebacks can regress easily because expected strings encode exact line/column/caret placement. Tests also protect invariants around “fully expanded statement” headers and partial rewrite slicing.
- Study notes: these tests are the clearest source for expected user-facing behavior; reading them alongside `sql_source.cc` is the fastest way to understand the model.
