# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/imp/Cargo.toml

## Purpose

Declares the actual proc-macro fixture crate `proc-macro-test-impl`, which exports test macros used by proc-macro-srv and CLI tests.

## Important APIs and Data Structures

Important manifest records are `[lib] proc-macro = true`, `doctest = false`, empty `[dependencies]`, and an empty `[workspace]` to isolate it from the parent workspace.

## Control Flow

Cargo builds this crate as a proc-macro dynamic library. Its source uses only `proc_macro` from the compiler and does not resolve external crates.

## Dependencies

Depends on Cargo proc-macro crate semantics and the compiler-provided `proc_macro` API. The `build.rs` adds a custom check-cfg declaration for `rust_analyzer`.

## Integration Points

Copied and built by `proc-macro-test/build.rs`; the resulting dylib is loaded by `proc-macro-srv` tests and CLI integration tests.

## Risks

Adding dependencies would require updating the lockfile and could make the fixture slower or less deterministic. Removing `[workspace]` could accidentally pull the fixture into the parent workspace and change dependency resolution.

## Test and Build Signals

Signals are successful nested cargo build and discovery of a proc-macro artifact in the build script's JSON messages.
