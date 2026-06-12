# Research: sources/rust/tests/rustdoc-ui/lints/bare-urls-limit.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on bare urls limit.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn duplicate_raw`.
Attributes shape the test surface: `#![deny(rustdoc::bare_urls)`, `#[doc = "good: <https://example.com/> \n\n"`, `#[doc = "bad: https://example.com/"`.
Documented links or markdown references include `[doc = "good: <https://example.com/> \n\n"]`, `[doc = "bad: https://example.com/"]`.
Representative first code token: `#[doc = "good: <https://example.com/> \n\n"]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn duplicate_raw`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `check-fail`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::bare_urls)`, `#[doc = "good: <https://example.com/> \n\n"`, `#[doc = "bad: https://example.com/"`. The file has 12 lines, giving a compact UI-test surface for golden-output review.
