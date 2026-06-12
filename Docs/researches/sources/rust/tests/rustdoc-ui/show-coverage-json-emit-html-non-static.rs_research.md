# Research: sources/rust/tests/rustdoc-ui/show-coverage-json-emit-html-non-static.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on show coverage json emit html non static.
Key local themes: `rustdoc`, `show-coverage`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`.
Representative first code token: `pub struct Foo;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options --show-coverage --output-format=json --emit=html-non-static-files`, `check-fail`. No inline `//~` diagnostic expectations were found in the source. The file has 5 lines, giving a compact UI-test surface for golden-output review.
