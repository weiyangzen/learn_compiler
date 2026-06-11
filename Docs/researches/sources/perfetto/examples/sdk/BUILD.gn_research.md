# Research: sources/perfetto/examples/sdk/BUILD.gn

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/BUILD.gn`
GN example build file defining four example executables against `libperfetto_client_experimental`, all marked `testonly`. The important configuration is the shared `PERFETTO_SDK_EXAMPLE_USE_INTERNAL_HEADERS` define and `../../gn:default_deps`; `example_system_wide`, `example_custom_data_source`, and `example_startup_trace` also pull `../../src/base`. Integration role is to wire SDK demos into the Perfetto GN graph; study note: there is no `example_console` target here even though the CMake file has one.
