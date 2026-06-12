# Research: sources/rust/src/build_helper/src/lib.rs

## Purpose

This crate root exports shared build-helper modules and constants used by bootstrap and CI tools.

## Important APIs and Data Structures

Public modules are `ci`, `drop_bomb`, `fs`, `git`, `npm`, `stage0_parser`, `targets`, and `util`, with `metrics` behind the `metrics` feature. Public constants `LLVM_PGO_CRATES` and `RUSTC_PGO_CRATES` list crate names used for profile-guided optimization workflows.

## Control Flow

Compilation starts here by exposing module boundaries. Downstream code imports helpers from this root, while feature flags decide whether metrics data structures are available. The PGO crate lists are static slices consumed directly by build scripts or bootstrap code.

## Dependencies

It depends on sibling modules and Cargo feature configuration. The constants are plain string slices and have no runtime dependencies.

## Integration Points

This is the stable integration surface for bootstrap, citool, and utility tests. Changes to module visibility or constant names ripple through Rust build infrastructure.

## Risks

Removing or renaming modules is a broad break. PGO crate list changes affect benchmark and optimization coverage, so they should track compiler workload expectations rather than arbitrary crate movement.

## Test and Build Signals

Signals are workspace compilation, no unresolved imports from bootstrap/citool, and PGO workflows still finding expected crate names.
