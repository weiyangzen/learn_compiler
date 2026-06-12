# Research: sources/rust/tests/ui/error-codes/e0119/conflict-with-std.rs

## Purpose
`sources/rust/tests/ui/error-codes/e0119/conflict-with-std.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 26 lines and 479 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Declared Rust items: `struct Q`, `struct S`, `struct X`, `impl AsRef<Q> for Box<Q>`, `impl From<S> for S`, `impl TryFrom<X> for X`, `fn as_ref`, `fn from`, `fn try_from`, `fn main`, `type Error`.
- Item-kind counts: `fn`=4, `impl`=3, `struct`=3, `type`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `impl AsRef<Q> for Box<Q> { //~ ERROR conflicting implementations`; `impl From<S> for S { //~ ERROR conflicting implementations`; `impl TryFrom<X> for X { //~ ERROR conflicting implementations`.

## Dependencies
- Imports: `use std::marker::PhantomData`, `use std::convert::{TryFrom, AsRef}`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `3`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
