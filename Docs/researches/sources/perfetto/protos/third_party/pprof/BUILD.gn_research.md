# Research: sources/perfetto/protos/third_party/pprof/BUILD.gn

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/pprof/BUILD.gn`
- Purpose: defines Perfetto proto generation for the third-party `pprof` profile schema.
- Key config: `perfetto_proto_library("@TYPE@")` with explicit `proto_generators = [ "zero", "cpp" ]`, source `profile.proto`, and descriptor emission to `profile.descriptor`.
- Dependencies: imports `proto_library.gni`; no extra public deps are shown here.
- Integration role: unlike the Android/Chrome extension targets, this one appears to package a standalone profile schema for both protozero and C++ consumption plus descriptor tooling.
- Risks: generator list is more opinionated here; changing supported generators affects downstream binary/tooling users directly. The actual schema is not shown, so only the build surface is visible.
- Study note: compare with other BUILD files to see that this target is descriptor-first and codegen-explicit rather than just extending TrackEvent.
