# Research: sources/perfetto/ui/src/base/zod_utils_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/zod_utils_unittest.ts`
Purpose: verifies supported schema introspection cases and explicit fallbacks to `unknown`. Important coverage: numeric min/max constraints, Zod enums including native string enums, rejection of numeric enums/object/array/record, and integer schemas. Study note: the tests pin the design choice that numeric enums are unsupported.
