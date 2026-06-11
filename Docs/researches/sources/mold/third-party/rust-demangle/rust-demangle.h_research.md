# Research: sources/mold/third-party/rust-demangle/rust-demangle.h

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/rust-demangle.h`
Purpose: public C header for the Rust demangler.

Important symbols/configuration: exposes `RUST_DEMANGLE_FLAG_VERBOSE`, `rust_demangle_with_callback`, and `rust_demangle`; wraps declarations in `extern "C"` for C++ consumers.

Dependencies/integration: included by the C implementation and by any embedding caller.

Risks/study notes: ownership contract is implicit from implementation: `rust_demangle` returns heap memory that callers must `free`.
