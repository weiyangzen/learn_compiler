# Research: sources/rust/tests/rustdoc-ui/output-format-doctest-emit.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on output format doctest emit.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `revisions: html-static-files dep-info`, `compile-flags: -Zunstable-options --output-format doctest`, `[html-static-files] compile-flags: --emit html-static-files`, `[dep-info] compile-flags: --emit dep-info`. No inline `//~` diagnostic expectations were found in the source. The file has 8 lines, giving a compact UI-test surface for golden-output review.
