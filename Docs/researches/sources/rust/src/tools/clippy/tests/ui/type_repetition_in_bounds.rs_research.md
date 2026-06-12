# Research: sources/rust/src/tools/clippy/tests/ui/type_repetition_in_bounds.rs

## Purpose

This Clippy UI fixture exercises `type_repetition_in_bounds` behavior around repeated type parameters in bounds. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `extra_unused_type_parameters, msrv, multiple_bound_locations, needless_maybe_sized, and type_repetition_in_bounds`.
- Expected diagnostic markers target: `type_repetition_in_bounds`.
- Local data structures/types include `LintBounds, LotsOfBounds, Foo, Bar, OpaqueParams, Trait, Issue14744, and ComplexType`.
- Functions and methods used as scenarios include `foo, bar, f, g, impl_trait, and main`.
- Impl blocks exercise `Unpin for Bar<A, B>, and Foo for String`.
- Harness attributes/directives include `#![deny(clippy::type_repetition_in_bounds)], and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `type_repetition_in_bounds`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `foo, bar, f, g, impl_trait, and main`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 15, 33, 108, 114, 140, 152, 161 bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers MSRV-gated cases, generic parameters and lifetime cases, trait or impl resolution, Vec allocation or collection cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and external `serde` crate.
- Notable imports/externs: `use serde::Deserialize, use std::ops::{Add, AddAssign, Div, DivAssign, Mul, MulAssign, Sub, SubAssign}, extern crate serde, use serde::{Deserialize, Serialize}, use std::fmt::Debug, and use std::hash::Hash`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `type_repetition_in_bounds` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 163 source lines; 7 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `extra_unused_type_parameters, msrv, multiple_bound_locations, needless_maybe_sized, and type_repetition_in_bounds`.
- Expected-failure signal comes from 7 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
