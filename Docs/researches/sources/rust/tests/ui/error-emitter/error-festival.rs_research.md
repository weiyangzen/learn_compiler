# Research: sources/rust/tests/ui/error-emitter/error-festival.rs

## Purpose
`sources/rust/tests/ui/error-emitter/error-festival.rs` is a rustc UI-test source focused on diagnostic rendering, span highlighting, multipart suggestions, and emitter output behavior. The file is driven by compiletest directives and embedded source expectations; it has 45 lines and 685 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Declared Rust items: `enum Question`, `fn main`, `const FOO`.
- Item-kind counts: `const`=1, `enum`=1, `fn`=1.
- `Question` variants include `Yes`, `No`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Inline diagnostics expected by compiletest: `//~^ ERROR E0368`; `//~^ ERROR E0425`; `//~^ ERROR E0599`; `//~^ ERROR E0600`; `//~^ ERROR E0603`; `//~^ ERROR E0604`; `//~^ ERROR E0605`; `//~^ ERROR E0054`; `... 2 additional entries omitted from this compact per-file summary.`.

## Dependencies
- Local modules declared: `foo`.

## Integration Points
- Belongs to `tests/ui/error-emitter`, so it integrates with rustc compiletest as a focused regression or behavior check for diagnostic rendering, span highlighting, multipart suggestions, and emitter output behavior.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `10`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
