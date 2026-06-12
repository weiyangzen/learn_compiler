# Research: sources/rust/Cargo.toml

## Purpose

`Cargo.toml` is the root Rust workspace manifest for the listed Rust source tree. It defines workspace membership, workspace dependency resolution behavior, exclusions, and a small set of package-specific profile overrides used by compiler tools and distribution wrappers.

## Important APIs/Data Structures

The main structures are Cargo manifest tables. `[workspace]` sets `resolver = "2"` and lists members including `compiler/rustc`, `src/build_helper`, `src/rustc-std-workspace/*`, `src/rustdoc-json-types`, and many tools under `src/tools`, such as `clippy`, `compiletest`, `miri`, `rustdoc`, `rustfmt`, `tidy`, `x`, and license/copyright helpers.

The `exclude` array keeps `build`, `compiler/rustc_codegen_cranelift`, `compiler/rustc_codegen_gcc`, `src/bootstrap`, `tests/rustdoc-gui`, and `obj` outside this workspace. Profile override tables tune specific packages: `rustc_thread_pool` disables release overflow checks, `lld-wrapper` and `wasm-component-ld-wrapper` strip debug data in release, and `test-float-parse` receives higher optimization in both dev and release profiles.

## Control Flow

The manifest has declarative control flow through Cargo. Cargo reads workspace members, applies resolver version 2 dependency unification rules, excludes explicitly named paths, then applies package profile overrides during compilation. Comments mark the member list as tidy-alphabetical, so tooling likely expects the list to remain sorted between the tidy markers.

## Dependencies

The manifest depends on Cargo workspace semantics and on the existence of the listed member paths. The commented `[patch.crates-io]` section documents how local or git dependency overrides should be introduced and notes that git dependencies must also be allowed by `src/tools/tidy/src/extdeps.rs`.

## Integration Points

This file is the entry point for Cargo commands in the Rust subtree and the source manifest for `Cargo.lock`. It coordinates compiler crates, standard-library workspace shims, and developer tools. It also integrates with tidy checks through the alphabetical markers and with distribution concerns through release profile overrides for wrapper binaries.

## Risks

Changing workspace membership affects what Cargo sees, which can alter the lockfile, build graph, CI scope, and package profile behavior. Removing exclusions can accidentally include generated build output or separately managed codegen backends. Profile overrides can mask runtime checks or change binary size/performance tradeoffs. Adding git patches without updating the documented allowlist path can create policy failures.

## Test/Build Signals

Useful signals are successful `cargo metadata --locked` from the workspace root, unchanged or intentionally changed `Cargo.lock`, and project tidy checks that validate member ordering and external dependency policy. Package-specific checks should target affected workspace members, especially if profile overrides or membership entries change.
