# Research: sources/rust/src/tools/clippy/tests/ui/strlen_on_c_strings.rs

## Purpose

This Clippy UI fixture exercises `strlen_on_c_strings` behavior around manual C string length queries. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `boxed_local, manual_c_str_literals, msrv, and strlen_on_c_strings`.
- Expected diagnostic markers target: `strlen_on_c_strings`.
- Functions and methods used as scenarios include `main, unsafe_identity, adjusted, msrv_1_78, and msrv_1_79`.
- Harness attributes/directives include `#![warn(clippy::strlen_on_c_strings)], and #![allow(clippy::manual_c_str_literals, clippy::boxed_local)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `strlen_on_c_strings`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, unsafe_identity, adjusted, msrv_1_78, and msrv_1_79`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 11, 16, 19, 23, 29, 31, 35, 41 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, MSRV-gated cases, const contexts, generic parameters and lifetime cases, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), C string / FFI-adjacent APIs, and synchronization or interior-mutability types.
- Notable imports/externs: `use libc::strlen, and use std::ffi::{CStr, CString}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `strlen_on_c_strings` and related lint interactions.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 68 source lines; 14 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `boxed_local, manual_c_str_literals, msrv, and strlen_on_c_strings`.
- Expected-failure signal comes from 14 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
