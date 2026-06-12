# Research: sources/rust/tests/ui/diagnostic_namespace/malformed_foreign_on_unimplemented.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes. In-file comments add: Do not ICE when encountering a malformed `#[diagnostic::on_unimplemented]` annotation in a dependency when incorrectly used (#124651).

## Important APIs/Data Structures
Primary Rust items: `fn missing_attr`, `fn duplicate_attr`, `fn not_meta_list`, `fn empty`, `fn wrong_delim`, `fn bad_formatter`, `fn no_implicit_args`, `fn missing_arg`, `fn bad_arg`, `fn main`. Important attributes: `#[diagnostic::on_unimplemented]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: edition:2021; aux-build:bad_on_unimplemented.rs; reference: attributes.diagnostic.on_unimplemented.syntax. Source-level dependencies: compiletest: aux-build:bad_on_unimplemented.rs; extern crate bad_on_unimplemented; use bad_on_unimplemented::*.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=9. Representative annotations: ERROR: E0277; ERROR: E0277; ERROR: E0277; ERROR: E0277. Build/test controls: edition:2021; aux-build:bad_on_unimplemented.rs.
