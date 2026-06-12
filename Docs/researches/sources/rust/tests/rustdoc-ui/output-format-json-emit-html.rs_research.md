# Research: sources/rust/tests/rustdoc-ui/output-format-json-emit-html.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on output format json emit html.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `revisions: html_static html_non_static`, `compile-flags: -Zunstable-options --output-format json`, `[html_static] compile-flags: --emit html-static-files`, `[html_non_static] compile-flags:  --emit html-non-static-files`. No inline `//~` diagnostic expectations were found in the source. The file has 7 lines, giving a compact UI-test surface for golden-output review.
