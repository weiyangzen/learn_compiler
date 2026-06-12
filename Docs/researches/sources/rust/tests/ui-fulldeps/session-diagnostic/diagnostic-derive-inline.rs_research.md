# Research: sources/rust/tests/ui-fulldeps/session-diagnostic/diagnostic-derive-inline.rs

## Purpose
This ui-fulldeps session-diagnostic test checks rustc diagnostic derive macro behavior, especially generated diagnostics for inline fields, doc comments, and subdiagnostic annotations. Source comments describe: "Tests error conditions for specifying diagnostics using #[derive(Diagnostic)]" "This test specifically tests diagnostic derives involving the inline fluent syntax." Compiletest directives include `normalize-stderr: "the following other types implement trait `IntoDiagArg`:(?:.*\n){0,9}\s+and \d+ others" -> "normalized in stderr"`, `normalize-stderr: "(COMPILER_DIR/.*\.rs):[0-9]+:[0-9]+" -> "$1:LL:CC"`, `ignore-stage1`, `ignore-beta`, `ignore-stable`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate rustc_span;`
- foreign block `extern crate rustc_macros;`
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_errors;`
- foreign block `extern crate rustc_session;`
- foreign block `extern crate core;`
- const item `const E0123: ErrCode`
- const item `const E0456: ErrCode`
- struct `struct Hello`
- enum `enum DiagnosticOnEnum`
- struct `struct WrongStructAttrStyle`
- struct `struct InvalidStructAttr`
- Feature gates used: `rustc_private`
- import `use rustc_span::symbol::Ident`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 51 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-beta`
- compiletest directive `ignore-stable`
- declares `extern crate rustc_span`
- declares `extern crate rustc_macros`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_errors`
- declares `extern crate rustc_session`
- imports `use rustc_span::symbol::Ident`
- imports `use rustc_span::Span`
- imports `use rustc_macros::{Diagnostic, Subdiagnostic}`
- imports `use rustc_middle::ty::Ty`
- imports `use rustc_errors::{Applicability, DiagMessage, ErrCode, MultiSpan}`

## Integration Points
- Integrates with rustc diagnostic derive macros and session diagnostic infrastructure, where generated code must match annotation contracts.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `ignore-stage1`; `ignore-beta`; `ignore-stable`
- Expected diagnostics are part of the pass condition (51 annotation(s) found).
- The source has 757 line(s), keeping the regression surface compact and reviewable.
