# Research: sources/perfetto/gn/BUILD.gn

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/BUILD.gn`
Core GN build orchestration for Perfetto: generates build-flag headers, defines default/public configs, and centralizes dependency groups for protobuf, zlib, sqlite, grpc, fuzzing, benchmarks, and other optional subsystems. The most important action is `gen_buildflags`, which serializes GN state into `perfetto_build_flags.h`; `default_deps`/`default_config`/`public_config` then propagate those settings through the tree. Study note: many later `.gni` templates assume these groups/configs exist, so this file is the root of GN-side feature composition and include-path propagation.
