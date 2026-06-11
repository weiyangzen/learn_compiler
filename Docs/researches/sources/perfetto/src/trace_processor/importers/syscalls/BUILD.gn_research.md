# Research: sources/perfetto/src/trace_processor/importers/syscalls/BUILD.gn

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/syscalls/BUILD.gn`
Purpose: GN build definitions for syscall import support. `source_set("full")` builds tracker code; `perfetto_unittest_source_set("unittests")` adds `syscall_tracker_unittest.cc`.

Important configuration: production deps include kernel syscall tables and common/storage/types layers; test deps add gtest/gmock. Study note: this target is small and self-contained compared with the proto importers.
