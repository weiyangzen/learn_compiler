# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils_unittest.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils_unittest.ts`
- Purpose: unit tests for `rows()` and `fromSqlBool()`.
- Important symbols: manual protobuf construction of a `QueryResult`, `createQueryResult`, and expectations covering mixed string/number/null cells plus SQLite-like boolean conversion.
- Dependencies/integration: tests only local utility behavior; no trace engine required.
- Risks/study notes: good reference for how query-result decoding is expected to behave, especially bigint/null handling in `rows()`.
