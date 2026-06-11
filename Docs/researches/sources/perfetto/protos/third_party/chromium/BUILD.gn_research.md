# Research: sources/perfetto/protos/third_party/chromium/BUILD.gn

Source group: `group-007478-1fe7014f81c1`
Grouped report: `Docs/researches/groups/group-007478-1fe7014f81c1_research.md`

## `sources/perfetto/protos/third_party/chromium/BUILD.gn`
- Purpose: top-level GN definition for Chromium Perfetto typed-event protos and derived descriptor artifacts.
- Key config: `perfetto_proto_library("@TYPE@")` compiles `chrome_track_event_sources`; exports TrackEvent as a public dep; emits `chrome_track_event.descriptor` rooted at `chrome_track_event_descriptor_source`.
- Descriptor tooling: `protozero_descriptor_diff("extension_descriptor")` subtracts core `trace.descriptor` from Chrome’s descriptor to produce `chrome_track_event_extension.descriptor`.
- Dependencies: imports `perfetto.gni`, `proto_library.gni`, `protozero_descriptor_diff.gni`, and `sources.gni`.
- Integration role: supports both codegen and descriptor-based tooling, especially trace processor/importer codegen via `generator_visibility`.
- Risks: descriptor diffing assumes the minuend/subtrahend relationship stays aligned; adding sources without updating `sources.gni` or wrapper import coverage can silently skew descriptor contents.
- Study note: this file is the build counterpart to Chrome’s large `TrackEvent` extension surface and the descriptor pipeline likely feeds Perfetto-side parsing/generation.
