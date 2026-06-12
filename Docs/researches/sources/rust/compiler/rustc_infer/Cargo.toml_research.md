# Research: sources/rust/compiler/rustc_infer/Cargo.toml

## Purpose

This manifest defines the `rustc_infer` crate, which provides rustc inference context machinery, canonical query support, region constraints, opaque type handling, and trait-related inference integration.

## Important APIs/Data Structures

The manifest itself exposes no APIs, but it configures compilation of modules such as `infer`, `traits`, diagnostics, canonicalization, and context adaptation. Doctests are disabled with `doctest = false`.

## Control Flow

Cargo builds the crate with edition 2024 and links internal compiler crates plus external utility crates. No feature table is defined in this file.

## Dependencies

Internal dependencies include `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_index`, `rustc_macros`, `rustc_middle`, `rustc_span`, and `rustc_type_ir`. External dependencies are `smallvec`, `thin-vec`, and `tracing`.

## Integration Points

`rustc_infer` sits between the type system, trait solving, diagnostics, and compiler queries. The listed source files show integration with `rustc_middle`, `rustc_type_ir::InferCtxtLike`, and canonical query response handling.

## Risks

Dependency drift can break deep compiler type contracts. Because there are no manifest features here, conditional behavior is mostly controlled in dependent crates and source-level cfgs.

## Test/Build Signals

Signals are successful crate compilation, rustc type-checking test suites, trait solver tests, and diagnostics builds that use derived `Diagnostic` types.
