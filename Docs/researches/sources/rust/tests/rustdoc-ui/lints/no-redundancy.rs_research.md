# Research: sources/rust/tests/rustdoc-ui/lints/no-redundancy.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on no redundancy. The file contains 2 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `fn func`.
Attributes shape the test surface: `#![deny(rustdoc::redundant_explicit_links)`.
Documented links or markdown references include `[Vec][std::vec::Vec#examples]`, `[This is just an \`Option\`][std::option::Option]`.
Representative first code token: `pub fn func() {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn func`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::redundant_explicit_links)`. The file has 7 lines, giving a compact UI-test surface for golden-output review.
