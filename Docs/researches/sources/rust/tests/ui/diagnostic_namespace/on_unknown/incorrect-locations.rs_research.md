# Research: sources/rust/tests/ui/diagnostic_namespace/on_unknown/incorrect-locations.rs

## Purpose
Exercises `#[diagnostic::on_unknown]` validation and formatting for unresolved-name diagnostics.

## Important APIs/Data Structures
Primary Rust items: `const CONST`, `static STATIC`, `type Type`, `enum Enum`, `fn fun`, `struct Struct`, `trait Trait`, `fn main`, `impl Enum`, `impl Trait for i32`. Important attributes: `#[diagnostic::on_unknown(message = "foo")]`, `#[diagnostic::on_unknown]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; the test is expected to compile and run successfully; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: run-pass. Source-level dependencies: extern crate std as other_std; use std::str::FromStr.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: WARN=11. Representative annotations: WARN: `#[diagnostic::on_unknown]` can only be applied to `use` statements; WARN: `#[diagnostic::on_unknown]` can only be applied to `use` statements; WARN: `#[diagnostic::on_unknown]` can only be applied to `use` statements; WARN: `#[diagnostic::on_unknown]` can only be applied to `use` statements. Build/test controls: run-pass.
