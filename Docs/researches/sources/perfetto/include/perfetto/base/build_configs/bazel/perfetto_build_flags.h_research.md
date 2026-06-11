# Research: sources/perfetto/include/perfetto/base/build_configs/bazel/perfetto_build_flags.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/build_configs/bazel/perfetto_build_flags.h`
- Generated Bazel build flags header analogous to the Android one but with a different feature profile: standalone build on, start daemons on, local symbolizer/LLVM demangle on, RE2 on, PCRE2 off, and many tracing daemons off.
- Integration provides a checked-in build-flags baseline for Bazel consumers. Risk is configuration drift: it must stay aligned with the intended Bazel build feature set.
