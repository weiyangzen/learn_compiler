# Research: sources/rust/library/rustc-std-workspace-std/Cargo.toml

## Purpose
This manifest defines an internal shim package that re-exports the standard library as `rustc-std-workspace-std` for rustc's workspace build.

## Important APIs/Data Structures
The package is version `1.99.0`, edition 2024, with `lib.rs` as the library path. It disables tests, benches, and docs and depends on local `../std`.

## Control Flow
Cargo builds the local `std` crate through this package, then the library file re-exports it.

## Dependencies
Its only dependency is the standard library crate at `../std`.

## Integration Points
This shim gives compiler workspace crates a Cargo package they can depend on when they need `std` in the build graph.

## Risks
The manifest should stay minimal. Package renames, target changes, or adding features could change bootstrap resolution.

## Test/Build Signals
Successful std workspace builds are the main signal. Local test/doc/bench targets are disabled.
