# Research: sources/perfetto/ui/src/base/registry_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/registry_unittest.ts`
Purpose: verifies registry lookup, collision handling, missing-key errors, and iteration. Important coverage: `kindRegistry` convenience path and runtime duplicate enforcement. Study note: no test covers disposal-based unregister, so that contract is source-only in this subset.
