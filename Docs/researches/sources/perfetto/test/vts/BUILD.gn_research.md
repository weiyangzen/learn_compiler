# Research: sources/perfetto/test/vts/BUILD.gn

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/vts/BUILD.gn`
Purpose: GN target defining static-library dependencies for VTS Perfetto tests on Android only. Important configuration is `assert(is_android)` and `static_library("perfetto_vts_deps")` with `complete_static_lib = true` and `testonly = true`. Dependencies include default Perfetto deps, gtest/gmock, base/test support, ftrace probe code, and `test_helper`. Integration role: build graph anchor used by Android/VTS packaging. Risk: the target is dependency-only; missing linkage requirements elsewhere would not be caught here.
