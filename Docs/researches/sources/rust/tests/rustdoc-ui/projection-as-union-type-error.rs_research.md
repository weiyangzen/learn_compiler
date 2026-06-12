# Research: sources/rust/tests/rustdoc-ui/projection-as-union-type-error.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on projection as union type error. Expected annotations cover ERROR diagnostics rather than normal successful documentation only. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `trait Identity`, `type Identity`, `type Foo`, `union Bar`.
Representative first code token: `pub trait Identity {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait Identity`, `type Identity`, `type Foo`, `union Bar`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=1. The file has 14 lines, giving a compact UI-test surface for golden-output review.
