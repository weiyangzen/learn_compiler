# Research: sources/perfetto/ui/src/base/array_utils_unittest.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/array_utils_unittest.ts`
- Purpose: unit coverage for the main array utility behaviors.
- Important symbols/config: tests cover `range`, `allUnique`, `arrayEquals`, `removeFalsyValues`, `moveArrayItem`, `min`, and `max`.
- Dependencies/integration: relies on the project test runner exposing `describe`, `it`, `test`, and `expect`; verifies both happy paths and some edge cases like empty arrays, `NaN`, and infinities.
- Risks/study notes: there is no coverage for `isArrayOf`, `valueIfAllEqual`, or `intersperse`; `moveArrayItem` bounds/error behavior is also untested.
