# Research: sources/perfetto/src/trace_processor/core/dataframe/dataframe_unittest.cc

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_unittest.cc`
- Purpose: broad unit coverage for query-plan bytecode generation, dataframe mutation semantics, sparse-null edge cases, cursor behavior, indexing, output layout, sort/distinct/limit planning, and concatenation/selection helpers.
- Important symbols: `DataframeBytecodeTest` formats bytecode and compares against whitespace-normalized golden strings; many tests assert exact opcode sequences for filter/sort/null/index/output strategies; runtime tests cover `Insert`, `GetCellUnchecked`, `SetCellUnchecked`, `TypedCursor`, `IN` filters with/without indexes, estimate fields, `HorizontalConcat`, and `SelectRows`.
- Dependencies: dataframe core headers, adhoc builder, typed cursor, query plan, string pool, regex/string utils, gtest/gmock.
- Integration role: this file is the visible executable spec for planner behavior. The golden bytecode tests document intended optimization choices and output-materialization rules better than comments alone.
- Risks: tests are tightly coupled to exact opcode order/register numbering, so legitimate planner refactors may require wide golden churn; many behaviors are only DCHECK/fatal guarded, so release-vs-debug coverage may differ.
- Study notes: especially useful cases are sparse-null translation, index-backed `IN` correctness/non-corruption regression tests, and sort/min-max optimization boundaries.
