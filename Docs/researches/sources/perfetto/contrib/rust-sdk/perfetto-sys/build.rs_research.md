# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/build.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/build.rs`
Build script that either compiles vendored `libperfetto_c` or links against an external shared library. Important knobs are `PERFETTO_SYS_INCLUDE_DIR`, `PERFETTO_SYS_LIB_DIR`, `PERFETTO_SYS_LIB_DEBUG`, `CXX`, and optional `bindgen`; it also compiles an `atomic_bool_check.cc` probe to enforce ABI assumptions about atomic bool layout. Risks are native toolchain dependence, environment-sensitive behavior, and the hard failure when the amalgamated source file is missing.
