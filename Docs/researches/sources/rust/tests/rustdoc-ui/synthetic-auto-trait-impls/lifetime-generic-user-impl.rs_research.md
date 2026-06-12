# Research: sources/rust/tests/rustdoc-ui/synthetic-auto-trait-impls/lifetime-generic-user-impl.rs

## Purpose
This source is a synthetic auto-trait implementation rendering test focused on lifetime generic user impl. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Inner`, `struct Outer`, `impl <anonymous impl>`, `trait Trait`.
Representative first code token: `pub struct Inner<'a, Q>(&'a (), Q);`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Inner`, `struct Outer`, `impl <anonymous impl>`, `trait Trait`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. The file has 11 lines, giving a compact UI-test surface for golden-output review.
