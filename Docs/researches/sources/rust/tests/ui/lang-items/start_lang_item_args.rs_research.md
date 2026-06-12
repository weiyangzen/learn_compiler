# Research: sources/rust/tests/ui/lang-items/start_lang_item_args.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `start_lang_item_args` under check-fail, revisions: missing_all_args missing_sigpipe_arg missing_ret start_ret too_many_args, revisions: main_ty main_args main_ret argc argv_inner_ptr argv sigpipe and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `start`
- function `main`
- trait `Copy`
- trait `Sized`
- trait `MetaSized`
- trait `PointeeSized`
- Feature gates: `lang_items`, `no_core`.
- Crate-level attributes/directives in code: `#![feature(lang_items, no_core)]`, `#![no_core]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include language item definition. Expected-failure annotations appear on 4 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `revisions: missing_all_args missing_sigpipe_arg missing_ret start_ret too_many_args`
- `revisions: main_ty main_args main_ret argc argv_inner_ptr argv sigpipe`

## Integration Points
- Rust UI harness directives: `check-fail`; `revisions: missing_all_args missing_sigpipe_arg missing_ret start_ret too_many_args`; `revisions: main_ty main_args main_ret argc argv_inner_ptr argv sigpipe`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `check-fail`, `revisions: missing_all_args missing_sigpipe_arg missing_ret start_ret too_many_args`, `revisions: main_ty main_args main_ret argc argv_inner_ptr argv sigpipe`.
- Representative expected errors: `//[missing_all_args]~^ ERROR lang item `start` function has wrong type [E0308]` | `//[missing_sigpipe_arg]~^ ERROR lang item `start` function has wrong type [E0308]` | `//[missing_ret]~^ ERROR lang item `start` function has wrong type [E0308]` | `//[start_ret]~^ ERROR lang item `start` function has wrong type [E0308]`.
- Source size: 105 lines, 2981 bytes; report generated from this file only.
