# Research: sources/perfetto/examples/shared_lib/BUILD.gn

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/shared_lib/BUILD.gn`
GN file for C shared-library API examples, explicitly blocked on Windows because C11 atomics support is insufficient for these executables. It defines `example_shlib_data_source` and `example_shlib_track_event`, both depending on `../../src/shared_lib:libperfetto_c` and `../../gn:default_deps`. Integration role is coverage for the public C ABI rather than the C++ SDK.
