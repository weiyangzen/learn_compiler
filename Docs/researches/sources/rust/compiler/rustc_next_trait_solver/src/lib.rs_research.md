# Research: sources/rust/compiler/rustc_next_trait_solver/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_next_trait_solver`. It documents the crate's role as the next-generation trait solver implementation and exposes its main module structure.

## Important APIs and Data Structures

- Crate-level allowances permit direct and inherent use of `rustc_type_ir` APIs.
- Public modules are `canonical`, `coherence`, `delegate`, `normalize`, `placeholder`, `resolve`, and `solve`.

## Control Flow

There is no runtime control flow in this file. Compilation starts here by applying crate attributes and making each solver subsystem available to downstream compiler crates.

## Dependencies

The file directly depends only on module files in the same crate and compiler lint attributes. Indirect dependencies are declared in `Cargo.toml` and used by the submodules.

## Integration Points

Downstream compiler crates import this crate through these public modules. The comments explicitly note that some code is shared with the old trait solver after being generalized for the new solver.

## Risks

Changing module visibility can break downstream imports. Removing the type-ir lint allowances before the crate has migrated away from those APIs would create build failures. Adding module exports here expands the public surface used by other compiler crates.

## Test and Build Signals

Signals are primarily crate compilation, rustc workspace builds, lint/tidy success for crate attributes, and downstream modules resolving imports from the public module list.
