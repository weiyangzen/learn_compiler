# Research: sources/rust/tests/ui/diagnostic_namespace/on_const/it_works_foreign.rs

## Purpose
Exercises `#[diagnostic::on_const]` customization for const-context diagnostics.

## Important APIs/Data Structures
Primary Rust items: `const _`.

## Control Flow
annotated source lines intentionally trigger compiler diagnostics.

## Dependencies
Compiletest directives: aux-build: non_const_impl.rs. Source-level dependencies: compiletest: aux-build: non_const_impl.rs; extern crate non_const_impl; use non_const_impl::X.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=2. Representative annotations: ERROR: : cannot call non-const operator in constants; NOTE: : impl defined here, but it is not `const`; NOTE: : limited to constant functions. Build/test controls: aux-build: non_const_impl.rs.
