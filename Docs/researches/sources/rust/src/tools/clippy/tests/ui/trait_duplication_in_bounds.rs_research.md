# Research: sources/rust/src/tools/clippy/tests/ui/trait_duplication_in_bounds.rs

## Purpose

This Clippy UI fixture exercises `trait_duplication_in_bounds` behavior around duplicated trait bounds. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `trait_duplication_in_bounds`.
- Expected diagnostic markers target: `trait_duplication_in_bounds`.
- Local data structures/types include `GoodSelfTraitBound, GoodSelfWhereClause, BadSelfTraitBound, BadSelfWhereClause, GoodTraitBound, GoodWhereClause, BadTraitBound, BadWhereClause, GoodStructBound, GoodStructWhereClause, GenericTrait, Clone, and ... 5 more`.
- Functions and methods used as scenarios include `bad_foo, bad_bar, good_bar, good_foo, f, no_error_separate_arg_bounds, good_generic, bad_generic, qualified_path, good_trait_object, bad_trait_object, is_base, is_derived, const_generic, and ... 6 more`.
- Impl blocks exercise `GoodTraitBound<T, U> for GoodStructBound<T, U>, GoodTraitBound<T, U> for GoodStructWhereClause, Proj for (), and Proj for i32`.
- Harness attributes/directives include `#![deny(clippy::trait_duplication_in_bounds)], #![allow(unused)], and #![feature(const_trait_impl)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `trait_duplication_in_bounds`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `bad_foo, bad_bar, good_bar, good_foo, f, and no_error_separate_arg_bounds`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 15, 44, 52, 67, 75, 109, 118 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers const contexts, generic parameters and lifetime cases, and trait or impl resolution so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::any::Any`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `trait_duplication_in_bounds` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 196 source lines; 11 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `trait_duplication_in_bounds`.
- Expected-failure signal comes from 11 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
