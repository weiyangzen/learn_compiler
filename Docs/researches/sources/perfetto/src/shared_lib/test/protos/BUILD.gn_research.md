# Research: sources/perfetto/src/shared_lib/test/protos/BUILD.gn

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/test/protos/BUILD.gn`
Purpose: test-only GN source set exposing generated ProtoZero C headers used by shared-lib tests. Important config is `source_set("protos")` with `testonly = true`; integration role is build-time surfacing of generated `.pzc.h` APIs; study note: this is header-only plumbing, so wire compatibility lives in the generated field numbers inside the headers.
