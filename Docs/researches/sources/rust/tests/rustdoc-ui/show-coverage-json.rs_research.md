# Research: sources/rust/tests/rustdoc-ui/show-coverage-json.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on show coverage json. The file contains 5 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`, `show-coverage`.

## Important APIs and Data Structures
Primary declared Rust items are `mod bar`, `struct Foo`.
Representative first code token: `mod bar {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Rustdoc scans documentation comments and extracts 2 fenced code block marker(s) for doctest or link processing. The declared items (`mod bar`, `struct Foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `pub use bar::Foo;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options --show-coverage --output-format=json`, `check-pass`. No inline `//~` diagnostic expectations were found in the source. Documentation contains 2 fenced block marker(s), which can affect doctest extraction or markdown parsing. The file has 13 lines, giving a compact UI-test surface for golden-output review.
