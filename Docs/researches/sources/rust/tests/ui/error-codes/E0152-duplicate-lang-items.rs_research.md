# Research: sources/rust/tests/ui/error-codes/E0152-duplicate-lang-items.rs

## Purpose
`sources/rust/tests/ui/error-codes/E0152-duplicate-lang-items.rs` is a rustc UI-test source focused on specific rustc diagnostic error-code behavior and examples. The file is driven by compiletest directives and embedded source expectations; it has 22 lines and 564 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `normalize-stderr: "loaded from .*libstd-.*.rmeta" -> "loaded from SYSROOT/libstd-*.rmeta"`, `dont-require-annotations: NOTE`.
- Crate attributes: `#![feature(lang_items)]`.
- Item attributes include `#[lang = "panic_impl"]`.
- Declared Rust items: `fn panic_impl`, `fn main`.
- Item-kind counts: `fn`=2.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~^ ERROR: found duplicate lang item \`panic_impl\``; `//~| NOTE first defined in crate \`std\``.

## Dependencies
- Imports: `use core::panic::PanicInfo`.
- External crates: `extern crate core`.
- Unstable features enabled or expected: `lang_items`.

## Integration Points
- Belongs to `tests/ui/error-codes`, so it integrates with rustc compiletest as a focused regression or behavior check for specific rustc diagnostic error-code behavior and examples.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It is part of the diagnostic stability surface and may also serve as documentation for a named error code or output format.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `normalize-stderr: "loaded from .*libstd-.*.rmeta" -> "loaded from SYSROOT/libstd-*.rmeta"`, `dont-require-annotations: NOTE`.
- Embedded diagnostic annotations: `2`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Filename maps this test to diagnostic code `E0152`.
