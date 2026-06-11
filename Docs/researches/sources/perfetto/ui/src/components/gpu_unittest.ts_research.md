# Research: sources/perfetto/ui/src/components/gpu_unittest.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/gpu_unittest.ts`
- Purpose: unit tests for `Gpu.displayName` and `Gpu.sortOrder`.
- Important symbols: test coverage for named vs unnamed GPUs and machine-first ordering.
- Dependencies/integration: exercises only `Gpu`.
- Risks/study notes: one test name says “empty string name uses empty string” but the assertion expects fallback `GPU 0`; the behavior and test body agree, but the description is stale.
