# Research: sources/lttng-tools/src/common/index/index.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/index/index.hpp`
- Purpose: declares the index-file object and lifecycle/read-write API.
- Important symbols/config: `lttng_index_file` stores fs handle, version, element length, owning trace chunk, and URCU refcount.
- Dependencies/integration/risks: higher-level consumer/trace code uses this to manage index sidecar files. The refcount contract is explicit and important because files are tied to trace chunk lifetime.
