# Research: sources/rust/tests/ui/error-codes/e0119/complex-impl.rs

## Purpose
`sources/rust/tests/ui/error-codes/e0119/complex-impl.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 11 lines and 203 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `aux-build:complex_impl_support.rs`.
- Declared Rust items: `struct Q`, `impl External for (Q, R)`, `fn main`.
- Item-kind counts: `fn`=1, `impl`=1, `struct`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `impl<R> External for (Q, R) {} //~ ERROR only traits defined`.

## Dependencies
- Imports: `use complex_impl_support::{External, M}`.
- External crates: `extern crate complex_impl_support`.
- Auxiliary build/integration directives: `aux-build:complex_impl_support.rs`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- Compiletest directives found: `aux-build:complex_impl_support.rs`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
