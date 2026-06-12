# Research: sources/rust/compiler/rustc_hir_typeck/Cargo.toml

## Purpose

This manifest defines the `rustc_hir_typeck` crate, the HIR type-checking crate for rustc. It declares the compiler-internal dependencies needed for expression checking, coercions, diagnostics, trait obligations, lints, and target-specific call/cast rules.

## Important APIs and Data Structures

The package is named `rustc_hir_typeck`, version `0.0.0`, edition `2024`. Dependencies include external crates `itertools`, `smallvec`, and `tracing`, plus many compiler crates: `rustc_abi`, `rustc_ast`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_hir_analysis`, `rustc_hir_pretty`, `rustc_index`, `rustc_infer`, `rustc_lint`, `rustc_macros`, `rustc_middle`, `rustc_session`, `rustc_span`, `rustc_target`, and `rustc_trait_selection`.

## Control Flow

Cargo uses the manifest to build type checking after its analysis, inference, middle, span, target, lint, and diagnostic dependencies are available. Runtime control flow lives in Rust source files rather than the manifest.

## Dependencies

The dependency set mirrors the crate's role: HIR inputs, middle type context outputs, inference and trait selection engines, diagnostic rendering, lints, target ABI knowledge, and helper collections. `rustc_hir_pretty` is specifically available for type-checker diagnostics that stringify HIR fragments.

## Integration Points

This crate sits between HIR lowering/analysis and later MIR/borrow-checking stages by producing typeck results and obligations. The manifest's dependency block is tidy-alphabetized for rustc repository checks.

## Risks

Dependency churn can create cycles in compiler crates or expand type-checker coupling. Removing `rustc_hir_pretty`, `rustc_trait_selection`, or `rustc_infer` would break diagnostics, obligation solving, or basic checking. External version changes for `itertools`, `smallvec`, or `tracing` must stay compatible with the compiler workspace.

## Test/Build Signals

Signals include successful `rustc_hir_typeck` compilation, rustc bootstrap checks, tidy dependency-order checks, and UI/typeck test suites compiling with this manifest.
