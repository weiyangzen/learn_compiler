# Research: sources/rust/tests/rustdoc-ui/invalid_const_in_lifetime_position.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on invalid const in lifetime position.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `trait X`, `type Y`, `fn f`.
Representative first code token: `trait X {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait X`, `type Y`, `fn f`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. The file has 6 lines, giving a compact UI-test surface for golden-output review.
