# Research: sources/perfetto/ui/src/trace_processor/perfetto_sql_type.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/perfetto_sql_type.ts`
- Purpose: Encodes PerfettoSQL type metadata, parsing from strings, equality checks, SQL/storage mapping, quantitative classification, icons, and stringification.
- Important symbols/config: `PerfettoSqlType`, `SimpleTypeKind`, `isIdType`, `typesEqual`, `underlyingSqlType`, `isQuantitativeType`, `PerfettoSqlTypes`, `SIMPLE_TYPES`, `SIMPLE_TYPE_KINDS`, `parsePerfettoSqlTypeFromString`.
- Dependencies/integration/risk: Uses `Result` wrappers from `base/result`. Notable behavior: plain `id` needs table/column context, parsing is case-insensitive by lowercasing input, and legacy aliases like `boolean`/`arg_set_id` are preserved for backward compatibility.
