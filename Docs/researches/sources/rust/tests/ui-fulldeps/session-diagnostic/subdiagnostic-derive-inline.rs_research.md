# Research: sources/rust/tests/ui-fulldeps/session-diagnostic/subdiagnostic-derive-inline.rs

## Purpose
This ui-fulldeps session-diagnostic test checks rustc diagnostic derive macro behavior, especially generated diagnostics for inline fields, doc comments, and subdiagnostic annotations. Source comments describe: "Tests error conditions for specifying inline subdiagnostics using #[derive(Subdiagnostic)]" "The proc_macro2 crate handles spans differently when on beta/stable release rather than nightly," Compiletest directives include `ignore-stage1`, `ignore-beta`, `ignore-stable`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate rustc_errors;`
- foreign block `extern crate rustc_macros;`
- foreign block `extern crate rustc_session;`
- foreign block `extern crate rustc_span;`
- foreign block `extern crate core;`
- struct `struct A`
- enum `enum B`
- struct `struct C`
- struct `struct D`
- struct `struct E`
- struct `struct F`
- struct `struct G`
- Feature gates used: `rustc_private`
- import `use rustc_errors::{Applicability, DiagMessage}`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 47 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-beta`
- compiletest directive `ignore-stable`
- declares `extern crate rustc_errors`
- declares `extern crate rustc_macros`
- declares `extern crate rustc_session`
- declares `extern crate rustc_span`
- declares `extern crate core`
- imports `use rustc_errors::{Applicability, DiagMessage}`
- imports `use rustc_macros::Subdiagnostic`
- imports `use rustc_span::Span`

## Integration Points
- Integrates with rustc diagnostic derive macros and session diagnostic infrastructure, where generated code must match annotation contracts.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `ignore-stage1`; `ignore-beta`; `ignore-stable`
- Expected diagnostics are part of the pass condition (47 annotation(s) found).
- The source has 814 line(s), keeping the regression surface compact and reviewable.
