# Research: sources/rust/tests/ui/diagnostic_namespace/on_unmatch_args/error_is_shown_in_downstream_crates.rs

## Purpose
Exercises `#[diagnostic::on_unmatch_args]` customization for macro argument mismatch diagnostics.

## Important APIs/Data Structures
Primary Rust items: `fn main`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `match` arms drive pattern or type-checking coverage; looping constructs exercise parser or control-flow diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks.

## Dependencies
Compiletest directives: aux-build:other.rs. Source-level dependencies: compiletest: aux-build:other.rs; extern crate other.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=4. Representative annotations: ERROR: invalid arguments to pair macro invocation; NOTE: expected a type and value here; NOTE: while trying to match `,`; NOTE: this macro expects a type and a value, like `pair!(u8, 0)`. Build/test controls: aux-build:other.rs.
