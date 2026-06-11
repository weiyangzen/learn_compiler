# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/metasql/unparenthesize.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/metasql/unparenthesize.sql`
- Purpose: token-level macro utility to strip parentheses from an expression list. Symbols: helper `__unparenthesize_identity` and `metasql_unparenthesize_exprlist`, implemented via `__intrinsic_token_apply!`. Integration: used by metaprogramming-heavy SQL like flamegraph grouping macros. Risk/study note: purely compile-time/token manipulation; misuse can create hard-to-debug SQL expansion issues.
