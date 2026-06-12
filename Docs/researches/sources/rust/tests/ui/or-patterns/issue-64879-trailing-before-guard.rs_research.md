# Research: sources/rust/tests/ui/or-patterns/issue-64879-trailing-before-guard.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: In this regression test we check that a trailing `|` in an or-pattern just before the `if` token of a `match` guard will receive parser recovery with an appropriate error message.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Enums: `E`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ run-rustfix`.
- Inline annotations expect diagnostics including `ERROR a trailing `|` is not allowed in an or-pattern`, `ERROR mismatched types`.
