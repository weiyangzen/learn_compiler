# Research: sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/BUILD.gn

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/BUILD.gn`
- Purpose: GN target for the PerfettoSQL lineage resolver library.
- Important configuration: gated by `enable_perfetto_trace_processor_sqlite`; target includes `lineage_resolver.cc/.h`.
- Dependencies: base utilities plus `parser:intrinsic_macro_expansion` and `syntaqlite`, indicating analysis depends on actual macro expansion and SQL AST parsing.
- Integration role: documented consumer is `trace_processor_shell analyze lineage`, but target is reusable by any in-tree caller.
- Risks/study notes: dependency on parser/macro machinery means lineage results track parser behavior closely, not a separate simplified grammar.
