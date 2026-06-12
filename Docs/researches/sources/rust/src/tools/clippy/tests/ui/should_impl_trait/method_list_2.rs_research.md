# Research: sources/rust/src/tools/clippy/tests/ui/should_impl_trait/method_list_2.rs

## Purpose

This Clippy UI fixture exercises `should_implement_trait` behavior around inherent methods that look like standard trait methods. It is not production runtime code; the source is compiled by the Clippy UI test harness to confirm which snippets emit diagnostics and which nearby snippets remain accepted. The file's expected diagnostics are encoded with `//~` annotations, so the source text and its stderr expectations form the test contract.

## Important APIs/Data Structures

- Crate-level Clippy controls mention: `missing_errors_doc, missing_panics_doc, missing_safety_doc, must_use_candidate, needless_lifetimes, needless_pass_by_value, return_self_not_must_use, unused_self, and wrong_self_convention`.
- Expected diagnostic markers target: `should_implement_trait`.
- Local data structures/types include `T`.
- Functions and methods used as scenarios include `main, eq, from_iter, from_str, hash, index, index_mut, into_iter, mul, neg, next, not, rem, shl, and ... 2 more`.
- Impl blocks exercise `T`.
- Harness attributes/directives include `//@revisions: edition2015 edition2021, //@[edition2015] edition:2015, //@[edition2021] edition:2021, and #![allow(`.

## Control Flow

- Compilation starts at crate attributes that enable or suppress lints, then type/function declarations create the positive and negative examples for `should_implement_trait`.
- `main` is present as the crate entry point, often only to make expression-level examples type-check.
- Scenario flow is distributed through `main, eq, from_iter, from_str, hash, and index`; these functions usually execute little or no meaningful runtime work and instead expose syntax, type, and HIR patterns to Clippy.
- Inline expectations on source line(s) 29, 35, 41, 47, 53, 59, 65, 71 and later bind diagnostics to exact statements or item declarations.
- The fixture deliberately covers configuration or revision-specific cases, generic parameters and lifetime cases, trait or impl resolution, panic/test attribute behavior, and string/slice cases so the lint is checked across more than one AST/HIR shape.

## Dependencies

- Direct API families used by the test include standard library (`std`), and synchronization or interior-mutability types.
- Notable imports/externs: `use std::ops::Mul, use std::rc::{self, Rc}, and use std::sync::{self, Arc}`.
- The main external dependency is the Clippy UI harness, which compiles this file with the annotated lint level and compares emitted diagnostics against expected output.

## Integration Points

- Located under `src/tools/clippy/tests/ui`, this file participates in Clippy's compiletest-style UI suite for `should_implement_trait` and related lint interactions.
- Revision or target directives affect how the harness invokes rustc: `//@revisions: edition2015 edition2021, //@[edition2015] edition:2015, and //@[edition2021] edition:2021`.
- If the corresponding `.stderr`/`.fixed` baselines exist in the Clippy tree, they are coupled to the diagnostic spans marked in this source file.

## Risks

- Because this is a diagnostic fixture, small edits to whitespace, spans, attributes, or example types can change UI output even when runtime behavior is irrelevant.
- Revision, edition, or target directives can produce multiple baselines; updating the fixture requires checking each configured run.
- Allow attributes suppress neighboring lints so the target behavior stays isolated; removing them may introduce unrelated failures.

## Test/Build Signals

- Build/test signal: 120 source lines; 15 expected diagnostic marker(s) in the listed source file.
- Lint-level signal comes from crate attributes mentioning `missing_errors_doc, missing_panics_doc, missing_safety_doc, must_use_candidate, needless_lifetimes, needless_pass_by_value, return_self_not_must_use, unused_self, and wrong_self_convention`.
- Expected-failure signal comes from 15 `//~` marker(s), which should correspond to stderr diagnostics during `cargo uitest`/Clippy UI runs.
- Runtime execution is not the purpose; placeholder panics such as `unimplemented!` are acceptable because compile-time linting is the checked behavior.
