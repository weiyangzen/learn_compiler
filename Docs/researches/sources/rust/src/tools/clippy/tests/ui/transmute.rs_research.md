# Research: sources/rust/src/tools/clippy/tests/ui/transmute.rs

## Purpose

This Clippy UI fixture exercises `transmute` behavior around unsafe transmute patterns that have clearer or safer forms. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `borrow_as_ptr, crosspointer_transmute, missing_transmute_annotations, needless_lifetimes, transmute_int_to_bool, transmute_ptr_to_ptr, and useless_transmute`.
- Expected diagnostic markers target: `crosspointer_transmute, transmute_int_to_bool, and useless_transmute`.
- Local data structures/types include `Usize`.
- Functions and methods used as scenarios include `my_int, my_vec, _generic, useless, _f, _f2, _f3, _f4, crosspointer, int_to_bool, bytes_to_str, issue16104, and main`.
- Macros under test include `take_ref`.
- Harness attributes/directives include `#![feature(f128)], #![feature(f16)], #![allow(, and //@no-rustfix`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `transmute`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `my_int, my_vec, _generic, useless, _f, and _f2`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 35, 38, 41, 49, 52, 55, 58, 61 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, local macros, const contexts, generic parameters and lifetime cases, transmute calls, Vec allocation or collection cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), `core` APIs, and macro expansion contexts.
- Notable imports/externs: `extern crate core, use std::mem::transmute as my_transmute, and use std::vec::Vec as MyVec`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `transmute` and related lint interactions.
- Rustfix integration signal: explicit `//@no-rustfix` prevents automated fix validation.
- The test also guards interactions with secondary diagnostics `crosspointer_transmute, transmute_int_to_bool, and useless_transmute` so regressions in neighboring lints are visible.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Macro expansion can obscure source spans, so expected diagnostics may depend on whether the lint reports call-site or definition-site locations.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 144 source lines; 17 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `borrow_as_ptr, crosspointer_transmute, missing_transmute_annotations, needless_lifetimes, transmute_int_to_bool, transmute_ptr_to_ptr, and useless_transmute`.
- Expected-failure signal comes from 17 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Rustfix signal: explicit `//@no-rustfix` prevents automated fix validation.
