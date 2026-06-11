# Research: sources/perfetto/gn/perfetto_cc_proto_descriptor.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_cc_proto_descriptor.gni`
Convenience wrapper that turns a proto descriptor file or descriptor-generating target into a C++ header containing a `constexpr std::array` blob, via `perfetto_cpp_blob_header`. Important parameters are `descriptor_target` vs `descriptor_path`, derived dependency handling, and optional namespace override. Integration role is bridging schema descriptors into compiled C++; main risk is generator/build-mode subtlety around `_gen` target names for Chromium/embedder cases.
