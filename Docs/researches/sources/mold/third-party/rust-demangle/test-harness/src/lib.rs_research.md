# Research: sources/mold/third-party/rust-demangle/test-harness/src/lib.rs

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/src/lib.rs`
Purpose: Rust wrapper API that mirrors `rustc-demangle` while invoking the C demangler and asserting output equivalence.

Important symbols/configuration: `Demangle` stores both the original string and `rustc_demangle::Demangle`; `to_string_maybe_verbose` compares Rust and C outputs, allowing only unicode-escape normalization differences via `equal_modulo_unicode_escapes`; `demangle_via_c` FFI-calls `rust_demangle` and frees its returned buffer.

Dependencies/integration: binds directly to the C library and Rust’s `rustc-demangle`, making this crate an oracle-based differential test harness.

Risks/study notes: mismatches panic immediately, so this is stricter than snapshot testing; FFI assumes C allocator compatibility for `free(out)`.
