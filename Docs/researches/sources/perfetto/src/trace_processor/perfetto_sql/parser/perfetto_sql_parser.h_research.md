# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser.h

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser.h`
Purpose: public iterator-style parser API for PerfettoSQL blocks, distinguishing Perfetto-specific DDL/control statements from pass-through SQLite SQL. Important symbols: `PerfettoSqlParser`, `Macro`, `Statement` variant, statement payload structs (`CreateFunction`, `CreateTable`, `CreateView`, `CreateIndex`, `DropIndex`, `Include`, `CreateMacro`, `SqliteSql`), `Reset/Next/statement/status`, and `statement_sql()/TakeStatementSql()` for source tracking. Deps: `SqlSource`, `FunctionPrototype`, `sql_argument::*`, `base::Status`, `FlatHashMap`; integration role is boundary between raw SQL text and trace-processor module/function/table loading. Risks/study notes: implementation is hidden behind `Impl`, so parsing/rewriting behavior is inferred only from types; comments show `status()` is mandatory after `Next()==false`, and move-out of `statement_sql_` creates a postcondition callers must respect.
