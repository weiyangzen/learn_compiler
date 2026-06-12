# Research: sources/rust/compiler/rustc_hir_id/Cargo.toml

## Purpose

This manifest defines the `rustc_hir_id` compiler crate. The crate isolates HIR identifier types so other compiler crates can depend on stable HIR ids without pulling in all of `rustc_hir`.

## Important APIs and Data Structures

The manifest declares package name `rustc_hir_id`, version `0.0.0`, and edition `2024`. Its dependencies are internal compiler crates: `rustc_data_structures`, `rustc_index`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.

## Control Flow

Cargo loads this manifest to build the crate before crates that need its id types. There is no runtime control flow in the manifest; the meaningful behavior is dependency resolution and crate metadata selection.

## Dependencies

`rustc_data_structures` supplies stable hash and collection macros, `rustc_index` supplies dense index newtypes, `rustc_macros` supplies derive macros, `rustc_serialize` supports encoding/decoding derives, and `rustc_span` supplies def-id and span-adjacent identity types.

## Integration Points

The crate is designed as a lightweight dependency boundary for compiler crates that need `HirId`, `OwnerId`, or `ItemLocalId` without depending on the larger HIR crate. The tidy alphabetical comments mark dependency ordering expectations used by rustc repository tooling.

## Risks

Adding broad dependencies would undermine the crate's purpose as a small id-only crate. Reordering dependencies outside tidy markers can trip repository tidy checks. Changing edition or crate name affects compiler workspace integration.

## Test/Build Signals

Build signals are successful `cargo check` or rustc bootstrap compilation for `rustc_hir_id` and dependent crates. Tidy should accept the alphabetized dependency block.
