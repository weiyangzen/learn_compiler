# Research: sources/perfetto/src/base/threading/BUILD.gn

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/threading/BUILD.gn`
GN build description for the `threading` submodule. It defines a `source_set("threading")` exporting the public threading extension headers, plus a `perfetto_unittest_source_set("unittests")` tied to gTest/gMock and base test support. Study point: only `thread_pool.cc` is compiled into this target, so any new threading source needs explicit inclusion here.
