# Research: sources/perfetto/protos/third_party/android/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/third_party/android/BUILD.gn`
Purpose: builds aggregated Android TrackEvent extension descriptors and a descriptor diff. Important config: `android_extensions_@TYPE@` depends publicly on framework/base and framework/native tracing protos, emits `android_extensions.descriptor`; `protozero_descriptor_diff("extension_descriptor")` subtracts core `trace.descriptor` to generate an extension-only descriptor. Integration role: packaging for Android-specific external extensions to Perfetto trace schemas. Risks/study: descriptor-diff generation is ABI tooling; target/name mismatches would break extension reflection.
