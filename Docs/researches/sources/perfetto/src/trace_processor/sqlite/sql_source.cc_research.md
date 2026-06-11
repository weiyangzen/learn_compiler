# Research: sources/perfetto/src/trace_processor/sqlite/sql_source.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sql_source.cc`
- Purpose: implements SQL provenance tracking, rewrite application, substring extraction, and traceback generation for user-visible SQL errors.
- Important symbols/configuration: `GetLineAndColumnForOffset`, `SqlContextAndCaretPos`, factory constructors like `FromExecuteQuery` and `FromMacroExpansion`, `AsTracebackForSqliteOffset`, `RewriteAllIgnoreExisting`, `Node::{AsTraceback,Substr,RewrittenOffsetToOriginalOffset}`, and `Rewriter::{Rewrite,Build}`. Compile-time guard rejects SQLite versions older than `3.41.2`.
- Dependencies: SQLite for error-offset compatibility, Perfetto logging/check macros, and string helpers like `base::StackString`.
- Integration role: used by `SqliteConnection` to attach source-aware stack frames to prepare/step errors; also supports macro/rewriter pipelines that transform SQL while preserving origin.
- Risks: offset mapping inside rewrites deliberately collapses any interior offset to rewrite start, which is pragmatic but lossy. Rewriter correctness depends on monotonic, non-overlapping rewrites and no crossing of existing rewrite boundaries. Substring logic around partial rewrite overlap is subtle and invariant-heavy.
- Study notes: the core mental model is a tree of `Node` rewrites plus a cached rewritten SQL string only when rewrites exist, avoiding unnecessary copies for unrewritten sources.
