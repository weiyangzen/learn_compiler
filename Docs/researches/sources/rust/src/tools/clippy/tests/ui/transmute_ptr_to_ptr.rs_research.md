# Research: sources/rust/src/tools/clippy/tests/ui/transmute_ptr_to_ptr.rs

## Purpose

This Clippy UI fixture exercises `transmute_ptr_to_ptr` behavior around pointer-to-pointer transmutes expressible as casts. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `borrow_as_ptr, missing_transmute_annotations, msrv, and transmute_ptr_to_ptr`.
- Expected diagnostic markers target: `transmute_ptr_to_ptr`.
- Local data structures/types include `LifetimeParam, GenericParam, PtrNamed, Ptr, Zst, and Ptr8`.
- Functions and methods used as scenarios include `transmute_lifetime_to_static, transmute_lifetime, transmute_ptr_to_ptr, issue1966, lifetime_to_static, msrv_1_37, msrv_1_38, msrv_1_64, msrv_1_65, and main`.
- Harness attributes/directives include `#![warn(clippy::transmute_ptr_to_ptr)], and #![allow(clippy::borrow_as_ptr, clippy::missing_transmute_annotations)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute_ptr_to_ptr`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `transmute_lifetime_to_static, transmute_lifetime, transmute_ptr_to_ptr, issue1966, lifetime_to_static, and msrv_1_37`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 40, 43, 47, 50, 55, 58, 62, 65 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, MSRV-gated cases, const contexts, generic parameters and lifetime cases, and transmute calls so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`).
- Notable imports/externs: `use std::mem::transmute`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute_ptr_to_ptr` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.
- The file contains negative or regression cases, so broadening lint detection may be a regression even if it adds more warnings.

## Test/Build Signals

- Build/test signal: 143 source lines; 20 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `borrow_as_ptr, missing_transmute_annotations, msrv, and transmute_ptr_to_ptr`.
- Expected-failure signal comes from 20 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
