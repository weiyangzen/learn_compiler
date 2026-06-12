# Research: sources/rust/tests/rustdoc-ui/lints/redundant_explicit_links-utf8.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on redundant explicit links utf8. The file contains 11 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover WARN diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `lint`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Broken`, `struct Broken2`, `struct Broken3`, `struct Broken4`, `struct Broken5`, `struct Err`.
Documented links or markdown references include `[\`…foo\`]`, `[\`…bar\`]`, `[\`Err\`]`, `[\`…\`]`, `[\`…\`][…]`, `[…………………………][Broken3]`, `[Broken3][…………………………]`.
Representative first code token: `pub struct Broken {}`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Broken`, `struct Broken2`, `struct Broken3`, `struct Broken4`, `struct Broken5`, `struct Err`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. Expected diagnostic markers: WARN=7. The file has 24 lines, giving a compact UI-test surface for golden-output review.
