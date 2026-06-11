# Research: sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.h`
- Purpose: public API and data model for lineage resolution.
- Important symbols: `SymbolRef`, `SymbolRefsByModule`, `DefinedSymbol`, `ResolvedModule`, `Resolver`.
- Dependencies: `FlatHashMap`, STL strings/vectors/unordered_set.
- Integration role: exported contract for callers wanting per-module defined symbols, explicit/implicit uses, undeclared dependencies, and parse errors.
- Risks/study notes: `kind` is stringly typed (`"table" | "view" | "function" | "macro"`), so downstream code must treat it as open text rather than enum-safe API.
