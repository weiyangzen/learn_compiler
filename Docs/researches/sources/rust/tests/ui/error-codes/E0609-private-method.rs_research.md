# Research: sources/rust/tests/ui/error-codes/E0609-private-method.rs

## Purpose
`sources/rust/tests/ui/error-codes/E0609-private-method.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 16 lines and 286 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Declared Rust items: `struct Foo`, `impl Foo`, `fn method`, `fn main`.
- Item-kind counts: `fn`=2, `impl`=1, `struct`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `f.method; //~ ERROR E0609`.

## Dependencies
- Local modules declared: `foo`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Filename maps this test to diagnostic code `E0609`.
