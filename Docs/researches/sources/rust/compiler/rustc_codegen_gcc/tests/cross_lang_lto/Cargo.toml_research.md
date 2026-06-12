# Research: sources/rust/compiler/rustc_codegen_gcc/tests/cross_lang_lto/Cargo.toml

## Purpose

`Cargo.toml` declares the `cross_lang_lto` package used to test Rust code linked with a C object under GCC linker-plugin LTO settings.

## Important APIs/Data Structures

The important data is Cargo metadata: package name/version/edition, dependency lock entries, workspace-local path dependencies, and any build configuration represented by the manifest or lockfile.

## Control Flow

Cargo reads the manifest or lockfile before invoking rustc. The file itself has declarative flow: package metadata selects sources, dependencies, and reproducible versions, then the surrounding `y cargo ...` wrapper chooses the GCC backend.

## Dependencies

It depends on Cargo's manifest or lockfile parser and on the adjacent test crate sources. The GCC backend is selected externally through rustc flags or the repository build wrapper rather than through this file alone.

## Integration Points

It integrates with the adjacent `src/main.rs` and `add.c` files. The surrounding comments and invocation use Cargo as the front end while `CG_RUSTFLAGS` and the `y` wrapper select GCC backend and linker-plugin-LTO behavior.

## Risks

Risks include stale lockfile metadata, package names that no longer match nearby sources, or dependency declarations that accidentally bypass the intended GCC backend test path.

## Test/Build Signals

Build signals come from `cargo check`, `cargo build`, or `cargo run` for the adjacent test crate under the GCC backend wrapper. A stable lockfile is also a signal that dependency resolution is reproducible.
