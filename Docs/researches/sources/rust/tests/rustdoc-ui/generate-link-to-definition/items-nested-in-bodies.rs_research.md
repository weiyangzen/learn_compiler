# Research: sources/rust/tests/rustdoc-ui/generate-link-to-definition/items-nested-in-bodies.rs

## Purpose
This source is a rustdoc link-to-definition generation test focused on items nested in bodies. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`, `generate-link-to-definition`.

## Important APIs and Data Structures
Primary declared Rust items are `fn scope`, `struct X`, `trait Trait`, `type Ty`, `fn func`, `impl <anonymous impl>`.
Representative first code token: `fn scope() {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn scope`, `struct X`, `trait Trait`, `type Ty`, `fn func`, `impl <anonymous impl>`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are HTML generation and source-span link-to-definition mapping.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Zunstable-options --generate-link-to-definition`, `check-pass`. No inline `//~` diagnostic expectations were found in the source. The file has 31 lines, giving a compact UI-test surface for golden-output review.
