# Research: sources/systemtap/coveragedb.cxx

Source group: `group-007647-dc95a6e314a3`
Grouped report: `Docs/researches/groups/group-007647-dc95a6e314a3_research.md`

## `sources/systemtap/coveragedb.cxx`
- Purpose: records translator-side coverage metadata into a per-kernel sqlite database and can print a text dump of used/unused probes, locals, functions, and globals.
- Important symbols: `print_coverage_info`, `update_coverage_db`, `has_table`, `has_index`, `sql_stmt`, `increment_element`, and the `sql_update_*` family. The database schema is a single `counts` table keyed by `(file, line, col, type, name)` plus a `tokens` unique index.
- Dependencies: compiled only under `#ifdef HAVE_LIBSQLITE3`. It depends heavily on `systemtap_session` layout from `session.h`, AST/source-location objects (`probe`, `functiondecl`, tokens, `source_loc`), and localized logging macros from `staputil.h`.
- Integration role: consumes semantic results already stored in `systemtap_session` after elaboration/analysis and persists “compiled” counts for coverage tracking. The DB filename is `s.data_path + "/" + s.kernel_release + ".db"`, so the coverage namespace is tied to kernel release.
- Risks: SQL is constructed by raw string concatenation with no escaping, so filenames/names containing quotes would break statements and could be injection-prone if hostile content reached source locations or names. Transactions use plain `begin`/`commit` with no rollback path. `executed` is present in schema but never updated. Error handling logs but generally keeps going. Table existence checks use `sqlite3_get_table`, which is simple but not scalable.
- Study notes: “coverage” here means compile-time inclusion/use, not runtime execution. The used/unused distinction comes from session vectors/maps populated elsewhere, so correctness depends on those earlier passes.
