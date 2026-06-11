# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal_unittest.ts

Source group: `group-007593-5c5d0f8b3fce`
Grouped report: `Docs/researches/groups/group-007593-5c5d0f8b3fce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/add_columns_function_modal_unittest.ts`
Purpose: unit coverage for the pure helpers in the function modal module.

Important symbols/configuration:
- Local mock builders: `createMockFunction`, `createMockModule`, `createMockSqlModules`, `createMockColumnInfo`.
- Tests cover:
  - expression generation for zero/single/multi-arg functions and missing bindings,
  - arg-type column filtering for numeric/string/unknown types,
  - modal validation rules,
  - `createFunctionColumn()` output shape and type parsing,
  - edit/new initialization in `createFunctionModalState()`.

Dependencies:
- Imports only the helper functions/types under test and Perfetto SQL type constants.

Integration role:
- Encodes expected modal behavior independently of Mithril rendering, which makes refactors safer.

Risks:
- The “missing binding” expectation explicitly accepts malformed SQL text (`test_func(col1, )`); this documents current behavior but also normalizes a weak lower-level API.
- `createFunctionModalState()` fallback test checks only missing selection, not whether other fields remain minimally sane.

Study notes:
- Tests show intended semantics: unknown arg/column types are permissive, and function columns preserve module and parsed return type.
