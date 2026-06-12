# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unused_must_use.rs

## Purpose
This handler reports values annotated `#[must_use]` that are produced and then ignored.

## Important APIs/data structures
It consumes `hir::UnusedMustUse<'db>`, uses optional custom messages from `d.message`, reports at `d.expr`, and emits `DiagnosticCode::RustcLint("unused_must_use")`.

## Control flow
The handler formats either `unused return value that must be used` or appends the custom must-use message. It constructs a stable diagnostic with no fix.

## Dependencies
The handler depends on upstream detection of must-use functions, methods, types, and expressions. It only uses crate diagnostics locally.

## Integration points
It maps to rustc lint `unused_must_use` and appears as a warning in IDE diagnostics.

## Risks
No quick fix is supplied, though common repairs include assigning to `_` or using the value. False positives would come from upstream must-use propagation.

## Test/build signals
Tests cover must-use function calls, method calls, custom messages, must-use types, ordinary non-must-use calls, and assignment-to-underscore suppression.
