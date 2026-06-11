# Research: sources/perfetto/include/perfetto/test/BUILD.gn

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/test/BUILD.gn`
GN build file defining a `test_support` source set with `testonly = true`. It exports one header, `traced_value_test_support.h`, and publicly depends on `../tracing:tracing`, so test helpers get the full tracing API transitively. Integration role is packaging lightweight public test utilities without adding implementation sources. Risk is minimal; it is a dependency-shaping file rather than logic.
