# Research: sources/rust/tests/rustdoc-ui/remap-path-prefix.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on remap path prefix.
Key local themes: `rustdoc`, `remap-path-prefix`, `diagnostic`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Representative first code token: `compile_error!(concat!("file!() = ", file!()));`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `revisions: with-diag-scope with-macro-scope with-debuginfo-scope with-doc-scope`, `revisions: without-scopes without-remap`, `[with-diag-scope] compile-flags: --remap-path-prefix={{src-base}}=remapped`, `[with-macro-scope] compile-flags: --remap-path-prefix={{src-base}}=remapped`, `[with-debuginfo-scope] compile-flags: --remap-path-prefix={{src-base}}=remapped`, `[with-doc-scope] compile-flags: --remap-path-prefix={{src-base}}=remapped`, `[without-scopes] compile-flags: --remap-path-prefix={{src-base}}=remapped`, `[with-diag-scope] compile-flags: -Zunstable-options --remap-path-scope=diagnostics`, `[with-macro-scope] compile-flags: -Zunstable-options --remap-path-scope=macro`, `[with-debuginfo-scope] compile-flags: -Zunstable-options --remap-path-scope=debuginfo`, plus 1 more directives. No inline `//~` diagnostic expectations were found in the source. The file has 28 lines, giving a compact UI-test surface for golden-output review.
