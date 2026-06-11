# Research: sources/perfetto/src/trace_processor/sqlite/sql_source.h

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sql_source.h`
- Purpose: public declaration of the `SqlSource` abstraction and its nested rewrite tree model.
- Important symbols: `SqlSource`, nested `Node`, nested `Rewrite`, nested `Rewriter`, factory constructors for different SQL origins, `AsTraceback`, `Substr`, `RewriteAllIgnoreExisting`, `IsRewritten`, `RewrittenOffsetToOriginalOffset`, and `RewriteForOriginalOffset`.
- Dependencies: standard containers plus Perfetto logging; no SQLite dependency in the header itself.
- Integration role: provides the API consumed by SQL execution and SQL transformation layers to preserve source context through rewrites and nested macro expansions.
- Risks: the API encodes several non-obvious invariants, especially `rewrites.empty() iff rewritten_sql_storage unset` and rewrite offset semantics. Misuse of `Rewriter` ordering rules would trigger checks, not graceful recovery.
- Study notes: the header comments are unusually valuable; they explain the rewrite tree with concrete SQL examples and are the best guide to intended semantics.
