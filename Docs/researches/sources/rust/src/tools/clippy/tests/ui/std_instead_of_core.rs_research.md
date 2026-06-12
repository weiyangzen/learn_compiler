# Research: sources/rust/src/tools/clippy/tests/ui/std_instead_of_core.rs

## Purpose

This Clippy UI fixture exercises `std_instead_of_core` behavior around std imports where core would suffice. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `alloc_instead_of_core, msrv, std_instead_of_alloc, and std_instead_of_core`.
- Expected diagnostic markers target: `std_instead_of_core`.
- Local data structures/types include `B`.
- Functions and methods used as scenarios include `std_instead_of_core, std_instead_of_alloc, alloc_instead_of_core, intrinsic, msrv_1_76, msrv_1_77, and issue15579`.
- Harness attributes/directives include `//@aux-build:proc_macro_derive.rs, #![warn(clippy::std_instead_of_core)], and #![allow(unused_imports, deprecated)]`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `std_instead_of_core`.
- Scenario flow is distributed through `std_instead_of_core, std_instead_of_alloc, alloc_instead_of_core, intrinsic, msrv_1_76, and msrv_1_77`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 14, 17, 23, 28, 35, 37, 41, 43 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers unsafe blocks or functions, MSRV-gated cases, and Vec allocation or collection cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), `core` APIs, `alloc` APIs, macro expansion contexts, and synchronization or interior-mutability types.
- Notable imports/externs: `extern crate alloc, extern crate proc_macro_derive, use std::hash::Hasher, use ::std::hash::Hash, use std::env, use std::fmt::{Debug, Result}, use std::{, use std::error::Error, use std::iter::Iterator, use std::vec, and ... 3 more`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `std_instead_of_core` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@aux-build:proc_macro_derive.rs`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Unsafe or uninitialized-memory examples are intentionally present; they should be treated as lint stimuli, not copied into production code.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 98 source lines; 15 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `alloc_instead_of_core, msrv, std_instead_of_alloc, and std_instead_of_core`.
- Expected-failure signal comes from 15 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
