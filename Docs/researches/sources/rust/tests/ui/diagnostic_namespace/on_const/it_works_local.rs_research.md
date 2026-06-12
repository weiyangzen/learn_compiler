# Research: sources/rust/tests/ui/diagnostic_namespace/on_const/it_works_local.rs

## Purpose
Exercises `#[diagnostic::on_const]` customization for const-context diagnostics.

## Important APIs/Data Structures
Primary Rust items: `struct X`, `const _`, `impl PartialEq for X`. Important attributes: `#[diagnostic::on_const( message = "my message", label = "my label", note = "my note", note = "my other note" )]`.

## Control Flow
annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
The file integrates directly with the UI test harness through its path, source annotations, and matching expected-output files.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=1, NOTE=2. Representative annotations: NOTE: : impl defined here, but it is not `const`; ERROR: : cannot call non-const operator in constants; NOTE: : limited to constant functions.
