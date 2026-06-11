# Research: sources/perfetto/buildtools/rustc-demangle-capi/rustc_demangle.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/buildtools/rustc-demangle-capi/rustc_demangle.h`
C++ stub for the `rustc-demangle-capi` crate used when building standalone `libunwindstack`. It exposes `rustc_demangle(const char*, char*, size_t*, int*)` but always returns `nullptr`, so callers get a linkable symbol without real demangling. Study note: this is a deliberate feature drop, so Rust symbol readability is sacrificed to simplify the build.
