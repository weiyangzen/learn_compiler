# Research: sources/sysprof/src/libsysprof/sysprof-callgraph.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph.c`
- Purpose: core callgraph builder and query engine over `SysprofDocumentTraceable` stacks.
- Important symbols/config: builds a tree rooted at synthetic `everything`, supports flags for threads, hiding system libs, bottom-up ordering, categorization, process filtering, left-heavy sort, and process merging; exposes symbol/caller/traceable/descendant queries.
- Dependencies/integration: depends on document symbolization, private symbol helpers, `SysprofAllocator`, `EggBitset`, descendants model, and frame/symbol wrappers; async construction runs in a worker thread.
- Risks/study notes: code explicitly acknowledges races if `traceables` model mutates during build; `sort_by_size_asc()` incorrectly reads both operands from `a`, so bitset intersection ordering optimization is buggy; many behaviors depend on synthetic root/process/thread symbols being stable across symbolization.
