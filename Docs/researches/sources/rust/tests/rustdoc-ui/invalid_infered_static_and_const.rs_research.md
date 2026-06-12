# Research: sources/rust/tests/rustdoc-ui/invalid_infered_static_and_const.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on invalid infered static and const. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Representative first code token: `const FOO: dyn Fn() -> _ = ""; //~ ERROR E0121`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=2. The file has 2 lines, giving a compact UI-test surface for golden-output review.
