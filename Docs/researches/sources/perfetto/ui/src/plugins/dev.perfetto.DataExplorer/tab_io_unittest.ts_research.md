# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/tab_io_unittest.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/tab_io_unittest.ts`
- Purpose: unit coverage for tab export/import shape validation and dashboard serialization/hydration robustness.
- Important coverage:
  `isSerializedTabExport`;
  `deserializeDashboardsFromExport` against malformed arrays, invalid items, and brush-filter edge cases;
  `serializeDashboardsForTab`, including BigInt-to-number conversion and omission of `graphTabId`;
  round-trip integrity through `JSON.stringify/parse`.
- Dependencies: types from `data_explorer`, `graph_io`, and `data_explorer_tabs_storage`.
- Integration role: guards import/export compatibility for Data Explorer tabs with embedded dashboards.
- Risks/gaps:
  tests validate permissive parsing behavior, but not version migration behavior beyond the visible schema.
  BigInt conversion is only tested for small values; overflow/precision behavior is not explored.
- Study notes: the malformed `dashboards` tests show this code intentionally treats imported JSON as hostile and drops invalid fragments rather than failing whole import.
