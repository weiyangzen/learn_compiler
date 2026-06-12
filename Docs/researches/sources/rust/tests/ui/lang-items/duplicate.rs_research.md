# Research: sources/rust/tests/ui/lang-items/duplicate.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `duplicate` under normalize-stderr: "loaded from .*libcore-.*.rmeta" -> "loaded from SYSROOT/libcore-*.rmeta" and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: no error.

## Important APIs/Data Structures
- trait `Sized`
- trait `Tuple`
- Feature gates: `lang_items`.
- Crate-level attributes/directives in code: `#![feature(lang_items)]`.

## Control Flow
The file is primarily declarative or diagnostic-oriented; the compiler front end processes attributes, items, and expected-error annotations without relying on a rich runtime path. Notable exercised operations include language item definition. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `normalize-stderr: "loaded from .*libcore-.*.rmeta" -> "loaded from SYSROOT/libcore-*.rmeta"`.
- Output normalization is part of integration with platform-independent stderr/stdout comparison.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `normalize-stderr: "loaded from .*libcore-.*.rmeta" -> "loaded from SYSROOT/libcore-*.rmeta"`.
- Representative expected errors: `//~^ ERROR: duplicate lang item`.
- Source size: 10 lines, 242 bytes; report generated from this file only.
