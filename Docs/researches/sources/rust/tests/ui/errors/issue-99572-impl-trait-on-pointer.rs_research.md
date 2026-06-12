# Research: sources/rust/tests/ui/errors/issue-99572-impl-trait-on-pointer.rs

## Purpose
`sources/rust/tests/ui/errors/issue-99572-impl-trait-on-pointer.rs` is a rustc UI-test source focused on miscellaneous diagnostics, remapped paths, target errors, and trait-span reporting. The file is driven by compiletest directives and embedded source expectations; it has 27 lines and 1295 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Declared Rust items: `struct LocalType`, `impl fmt::Display for *mut LocalType`, `impl marker::Copy for *mut T`, `fn fmt`, `fn main`.
- Item-kind counts: `fn`=2, `impl`=2, `struct`=1.
- Macro calls visible in the test include `write!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~^ ERROR only traits defined in the current crate can be implemented for arbitrary types`; `//~| NOTE impl doesn't have any local type before any uncovered type parameters`; `//~| NOTE for more information see https://doc.rust-lang.org/reference/items/implementations.html#orphan-rules`; `//~| NOTE \`*mut LocalType\` is not defined in the current crate because raw pointers are always foreign`; `//~| NOTE define and implement a trait or new type instead`; `//~| HELP consider introducing a new wrapper type`; `//~^ ERROR only traits defined in the current crate can be implemented for arbitrary types`; `//~| NOTE impl doesn't have any local type before any uncovered type parameters`; `... 3 additional entries omitted from this compact per-file summary.`.

## Dependencies
- Imports: `use std::{fmt, marker}`.

## Integration Points
- Belongs to `tests/ui/errors`, so it integrates with rustc compiletest as a focused regression or behavior check for miscellaneous diagnostics, remapped paths, target errors, and trait-span reporting.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `11`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
