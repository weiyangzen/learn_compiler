# Research: sources/perfetto/test/cts/BUILD.gn

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/BUILD.gn`
Purpose: GN targets for CTS-native test dependencies. Important configuration: `assert(is_android)`, `perfetto_cts_deps` static library with core CTS sources and protocol/test deps, plus `perfetto_cts_jni_deps` for JNI-side helpers. Dependencies: Perfetto client libs, test helper, gtest/gmock, profiling/config protos, filter bytecode generator. Integration role: build graph root for Android CTS native tests. Study note: `complete_static_lib = true` suggests these are aggregation libraries for downstream test binaries/APKs.
