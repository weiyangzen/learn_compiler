# Research: sources/rust/compiler/rustc_ty_utils/Cargo.toml

## Purpose
This manifest defines the `rustc_ty_utils` compiler crate, which hosts miscellaneous type-system query providers and helpers.

## Important APIs/Data Structures
The package uses edition 2024 and depends on many compiler crates: ABI, data structures, errors, hashes, HIR, indexes, inference, macros, middle, session, span, target, trait selection, plus `itertools` and `tracing`.

## Control Flow
Cargo includes this crate in the compiler workspace. The dependency set enables provider modules for ABI computation, associated items, constants, diagnostics, layout-related utilities, and trait queries.

## Dependencies
The manifest has no feature section. All dependencies are direct path or crate dependencies and are ordered under tidy alphabetical markers.

## Integration Points
`rustc_ty_utils/src/lib.rs` uses this manifest to compile provider modules that populate rustc's query provider table. The files in this work item are selected modules from that crate.

## Risks
Adding or removing dependencies can affect stage builds and tidy. Because this is a central utility crate, dependency cycles are a practical risk when moving code between compiler crates.

## Test/Build Signals
Signals include rustc workspace compilation, tidy dependency-order checks, and successful linking of type utility query providers.
