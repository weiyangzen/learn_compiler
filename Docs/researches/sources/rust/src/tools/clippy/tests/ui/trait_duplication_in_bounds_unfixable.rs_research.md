# Research: sources/rust/src/tools/clippy/tests/ui/trait_duplication_in_bounds_unfixable.rs

## Purpose

This Clippy UI fixture exercises `trait_duplication_in_bounds` behavior around duplicated trait bounds. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `multiple_bound_locations, and trait_duplication_in_bounds`.
- Expected diagnostic markers target: `trait_duplication_in_bounds`.
- Local data structures/types include `T, U, ZZ, BadTrait, Life, Iter, Foo, FooIter, MultiProductIter, MultiProduct, MergeBy, Trait, and ... 1 more`.
- Functions and methods used as scenarios include `bad_foo, good_bar, good_foo, good_foobar, f, g, h, into_group_btreemap, bar, impl_trait, multi_cartesian_product, clone, and main`.
- Impl blocks exercise `T for Life, U for Life, Clone for MergeBy<I, J, F>, and ImplTrait<(A, B)> for Foo where Foo: ImplTrait<A> + ImplTrait<B>`.
- Harness attributes/directives include `#![deny(clippy::trait_duplication_in_bounds)], and #![allow(clippy::multiple_bound_locations)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `trait_duplication_in_bounds`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `bad_foo, good_bar, good_foo, good_foobar, f, and g`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 8, 9, 39, 54, 61, 62, 67, 104 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers generic parameters and lifetime cases, trait or impl resolution, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::collections::BTreeMap, use std::ops::{Add, AddAssign, Div, DivAssign, Mul, MulAssign, Sub, SubAssign}, and use std::iter::Peekable`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `trait_duplication_in_bounds` and related lint interactions.
- Rustfix integration signal: filename marks this as an unfixable or non-rustfix fixture.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 177 source lines; 8 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `multiple_bound_locations, and trait_duplication_in_bounds`.
- Expected-failure signal comes from 8 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: filename marks this as an unfixable or non-rustfix fixture.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
