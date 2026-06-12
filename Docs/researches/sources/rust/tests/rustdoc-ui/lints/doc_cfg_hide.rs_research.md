# Research: sources/rust/tests/rustdoc-ui/lints/doc_cfg_hide.rs

## Purpose
This source is a rustdoc lint emission and lint-level handling test focused on doc cfg hide. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `doc_cfg`, `rustdoc`, `lint`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![deny(invalid_doc_attributes)`, `#![feature(doc_cfg)`, `#![doc(auto_cfg(hide = "test"))`, `#![doc(auto_cfg(hide))`, `#![doc(auto_cfg(hide(not(windows))))`.
Documented links or markdown references include `[doc(auto_cfg(hide = "test"))]`, `[doc(auto_cfg(hide))]`, `[doc(auto_cfg(hide(not(windows))))]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc lint registration, lint-level propagation, and rendered diagnostic text.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. Expected diagnostic markers: ERROR=3. Crate/item attributes observed include `#![deny(invalid_doc_attributes)`, `#![feature(doc_cfg)`, `#![doc(auto_cfg(hide = "test"))`, `#![doc(auto_cfg(hide))`, `#![doc(auto_cfg(hide(not(windows))))`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
