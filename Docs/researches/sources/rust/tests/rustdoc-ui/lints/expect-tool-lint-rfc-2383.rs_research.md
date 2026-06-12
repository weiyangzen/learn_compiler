# Research: sources/rust/tests/rustdoc-ui/lints/expect-tool-lint-rfc-2383.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on expect tool lint rfc 2383. The file contains 23 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `mod rustc_ok`, `fn rustc_lints`, `mod rustc_warn`, `mod rustdoc_ok`, `fn foo`, `fn bar`, `fn baz`, `mod rustdoc_warn`, `mod clippy_ok`, `fn burger`, `mod clippy_warn`, `fn main`.
Attributes shape the test surface: `#![expect(rustdoc::missing_crate_level_docs)`, `#[expect(dead_code)`, `#[expect(invalid_nan_comparisons)`, `#[expect(rustdoc::broken_intra_doc_links)`, `#[expect(rustdoc::invalid_html_tags)`, `#[expect(rustdoc::bare_urls)`, `#[expect(clippy::almost_swapped)`, `#[expect(clippy::bytes_nth)`, `#[expect(clippy::if_same_then_else)`, `#[expect(clippy::logic_bug)`.
Documented links or markdown references include `[expect]`, `[\`Nonexistent\`]`, `[\`bar\`]`.
Representative first code token: `mod rustc_ok {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod rustc_ok`, `fn rustc_lints`, `mod rustc_warn`, `mod rustdoc_ok`, `fn foo`, `fn bar`, `fn baz`, `mod rustdoc_warn`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![expect(rustdoc::missing_crate_level_docs)`, `#[expect(dead_code)`, `#[expect(invalid_nan_comparisons)`, `#[expect(rustdoc::broken_intra_doc_links)`, `#[expect(rustdoc::invalid_html_tags)`, `#[expect(rustdoc::bare_urls)`, `#[expect(clippy::almost_swapped)`, `#[expect(clippy::bytes_nth)`, plus 2 more. The file has 155 lines, giving a compact UI-test surface for golden-output review.
