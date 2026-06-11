# Research: sources/perfetto/src/android_internal/BUILD.gn

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/BUILD.gn`
Builds Android-only internal bridge code. `libperfetto_android_internal` is gated by `perfetto_build_with_android`, links many platform-only libs/HALs, and explicitly forbids deps on normal Perfetto headers/base/tracing targets to avoid ODR issues when two `.so`s are loaded in one process. `headers` exposes the C ABI shim headers; `lazy_library_loader` is the standalone-side dlopen helper and links `dl` off Windows. Risk/study note: this file defines the ABI and linkage boundary for all `android_internal` calls.
