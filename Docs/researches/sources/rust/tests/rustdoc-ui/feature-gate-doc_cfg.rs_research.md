# Research: sources/rust/tests/rustdoc-ui/feature-gate-doc_cfg.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on feature gate doc cfg. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `doc_cfg`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![doc(auto_cfg)`, `#![doc(auto_cfg(false))`, `#![doc(auto_cfg(true))`, `#![doc(auto_cfg(hide(feature = "solecism")))`, `#![doc(auto_cfg(show(feature = "bla")))`, `#![doc(cfg(feature = "solecism"))`.
Documented links or markdown references include `[doc(auto_cfg)]`, `[doc(auto_cfg(false))]`, `[doc(auto_cfg(true))]`, `[doc(auto_cfg(hide(feature = "solecism")))]`, `[doc(auto_cfg(show(feature = "bla")))]`, `[doc(cfg(feature = "solecism"))]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=6. Crate/item attributes observed include `#![doc(auto_cfg)`, `#![doc(auto_cfg(false))`, `#![doc(auto_cfg(true))`, `#![doc(auto_cfg(hide(feature = "solecism")))`, `#![doc(auto_cfg(show(feature = "bla")))`, `#![doc(cfg(feature = "solecism"))`. The file has 6 lines, giving a compact UI-test surface for golden-output review.
