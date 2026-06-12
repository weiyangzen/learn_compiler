# Research: sources/rust/tests/ui/error-emitter/highlighting.rs

## Purpose
`sources/rust/tests/ui/error-emitter/highlighting.rs` is a rustc UI-test source focused on diagnostic rendering, span highlighting, multipart suggestions, and emitter output behavior. The file is driven by compiletest directives and embedded source expectations; it has 24 lines and 596 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `compile-flags: --error-format=human --color=always`, `edition:2018`.
- Declared Rust items: `fn query`, `fn wrapped_fn`, `fn main`.
- Item-kind counts: `fn`=3.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~? RAW [35mfor<'a> [0m`.

## Dependencies
- Imports: `use core::pin::Pin`, `use core::future::Future`, `use core::any::Any`.
- Compiler flags from the source: `compile-flags: --error-format=human --color=always`.

## Integration Points
- Belongs to `tests/ui/error-emitter`, so it integrates with rustc compiletest as a focused regression or behavior check for diagnostic rendering, span highlighting, multipart suggestions, and emitter output behavior.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.
- Edition and async lowering can affect parsing/capture behavior, so edition directives must stay aligned with the syntax being exercised.

## Test/Build Signals
- Compiletest directives found: `compile-flags: --error-format=human --color=always`, `edition:2018`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
