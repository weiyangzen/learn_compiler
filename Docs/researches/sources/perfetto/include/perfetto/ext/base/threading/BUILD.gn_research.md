# Research: sources/perfetto/include/perfetto/ext/base/threading/BUILD.gn

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/threading/BUILD.gn`
Purpose: GN target for the threading extension headers. Important configuration: source set `threading` exports `thread_pool.h` and depends on `..:base` plus GN `default_deps`. Integration role: separates the bounded CPU thread pool into its own small public target. Study note: this target is header-only at the include surface shown here.
