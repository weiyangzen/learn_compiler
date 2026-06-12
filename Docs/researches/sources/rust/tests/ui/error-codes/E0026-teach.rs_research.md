# Research: sources/rust/tests/ui/error-codes/E0026-teach.rs

## Purpose
`sources/rust/tests/ui/error-codes/E0026-teach.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 14 lines and 252 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `compile-flags: -Z teach`.
- Declared Rust items: `struct Thing`, `fn main`.
- Item-kind counts: `fn`=1, `struct`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Inline diagnostics expected by compiletest: `//~^ ERROR struct \`Thing\` does not have a field named \`z\` [E0026]`.

## Dependencies
- Compiler flags from the source: `compile-flags: -Z teach`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `compile-flags: -Z teach`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Filename maps this test to diagnostic code `E0026`.
