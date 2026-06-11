# Research: sources/perfetto/ui/src/base/perfetto_sql_lang/language.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/perfetto_sql_lang/language.ts`
Purpose: lazy-initialized CodeMirror/Lezer language support for Perfetto SQL. Important symbols: cached `LRLanguage`, `perfettoSql()` returning `LanguageSupport`, parser configuration for indentation/folding/highlighting, and debug helper `parseAndPrintTree()`. Dependencies/integration: imports `@codemirror/language`, `@lezer/highlight`, `@lezer/common`, and compiled `perfetto_sql.grammar`; intended for editor surfaces and test/debug scenarios. Risks/study notes: lazy init is deliberate to reduce test/import overhead; `parseAndPrintTree()` logs to console and is debug-only.
