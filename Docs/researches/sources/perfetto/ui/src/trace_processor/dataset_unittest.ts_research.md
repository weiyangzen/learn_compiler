# Research: sources/perfetto/ui/src/trace_processor/dataset_unittest.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/dataset_unittest.ts`
- Purpose: Unit-tests SQL generation, schema inference, join elimination, filter merging, and lineage behavior of dataset abstractions.
- Important symbols/config: Covers `SourceDataset`, `UnionDataset`, `UnionDatasetWithLineage`; asserts literal SQL strings and schema/type outcomes using `NUM`, `STR`, `LONG`, nullable variants, and `UNKNOWN`.
- Dependencies/integration/risk: Tight spec for stringified SQL output, so formatting or optimization changes require synchronized test updates. Good study map for intended semantics of `dataset.ts`.
