# Research: sources/rust/library/alloc/Cargo.toml

## Purpose
This manifest defines the in-tree `alloc` crate, Rust's core allocation and collections library for environments with allocator support but without full `std`.

## Important APIs and Data Structures
The package is named `alloc`, version `0.0.0`, edition `2024`, licensed `MIT OR Apache-2.0`, with autotests/autobenches disabled. The library disables built-in test and bench harnesses.

Dependencies are local `core` with `public = true` and local `compiler_builtins` with the `compiler-builtins` feature. Features include `compiler-builtins-mem`, `compiler-builtins-c`, and `optimize_for_size`.

The lint configuration warns for unexpected cfgs and explicitly allows `no_global_oom_handling`, `no_rc`, and `no_sync`.

## Control Flow
Cargo uses the manifest to compile `alloc` with selected features and cfg validation. Feature flags propagate to `compiler_builtins` or `core` and alter implementation availability.

## Dependencies
The crate depends on `core` as a public dependency, reflecting that `alloc` APIs expose core types. It uses `compiler_builtins` for low-level runtime support and optional memory/C implementations.

## Integration Points
The `alloc` crate is a workspace member dependency of `std`, panic crates, and many standard-library components. Its cfg flags gate APIs for targets without global OOM handling, reference counting, or synchronization.

## Risks
Feature changes affect target portability and binary size/performance. Public dependency settings are part of crate API behavior. Unexpected cfg checking can break builds if new cfg names are introduced without manifest updates.

## Test and Build Signals
Build signals include compiling `alloc` under normal, no-global-OOM, no-rc, no-sync, and size-optimized configurations. Standard-library and `alloctests` builds are the main integration tests.
