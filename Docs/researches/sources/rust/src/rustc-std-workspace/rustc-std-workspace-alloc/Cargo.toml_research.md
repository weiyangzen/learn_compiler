# Research: sources/rust/src/rustc-std-workspace/rustc-std-workspace-alloc/Cargo.toml

## Purpose
This manifest defines the `rustc-std-workspace-alloc` shim crate used to integrate crates.io crates into the Rust standard library workspace.

## Important APIs/Data Structures
The package metadata sets name `rustc-std-workspace-alloc`, version `1.0.1`, edition `2021`, dual MIT/Apache-2.0 licensing, and a repository path under `src/rustc-std-workspace`.

## Control Flow
There is no executable control flow in the manifest. Cargo consumes it to build the corresponding `src/lib.rs` crate.

## Dependencies
The manifest declares no dependencies. The library source itself reexports the compiler-provided `alloc` crate.

## Integration Points
This package gives crates in the standard library workspace a stable crate name for accessing `alloc` through workspace dependency wiring.

## Risks
Because the manifest is intentionally minimal, package identity and edition are the main compatibility surface. Version or name changes could break workspace consumers expecting this shim.

## Test/Build Signals
Build signal is Cargo successfully resolving and compiling the shim crate as part of the Rust workspace.
