# Research: sources/rust/tests/rustdoc-ui/invalid-cfg.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on invalid cfg. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `doc_cfg`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct S`, `struct X`, `struct Y`, `struct Z`.
Attributes shape the test surface: `#![feature(doc_cfg)`, `#[doc(cfg = "x")`, `#[doc(cfg(x, y))`, `#[doc(hidden)`.
Documented links or markdown references include `[doc(cfg = "x")]`, `[doc(cfg(x, y))]`, `[doc(hidden)]`.
Representative first code token: `#[doc(cfg = "x")] //~ ERROR malformed \`doc\` attribute input`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct S`, `struct X`, `struct Y`, `struct Z`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=8. Crate/item attributes observed include `#![feature(doc_cfg)`, `#[doc(cfg = "x")`, `#[doc(cfg(x, y))`, `#[doc(hidden)`. The file has 21 lines, giving a compact UI-test surface for golden-output review.
