# Research: sources/rust/tests/rustdoc-ui/intra-doc/disambiguator-endswith-named-suffix.rs

## Purpose
This source is a intra-doc link resolution test focused on disambiguator endswith named suffix. The file contains 101 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover WARN diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `macro_rules! m`, `fn f`.
Attributes shape the test surface: `#[macro_export`.
Documented links or markdown references include `[struct@m!()]`, `[struct@m!{}]`, `[struct@m![]`, `[struct@f()]`, `[struct@m!]`, `[enum@m!()]`, `[enum@m!{}]`, `[enum@m![]`, `[enum@f()]`, `[enum@m!]`.
Representative first code token: `#[macro_export]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`macro_rules! m`, `fn f`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `normalize-stderr: "nightly|beta|1\.[0-9][0-9]\.[0-9]" -> "$$CHANNEL"`. Expected diagnostic markers: WARN=61. Crate/item attributes observed include `#[macro_export`. The file has 111 lines, giving a compact UI-test surface for golden-output review.
