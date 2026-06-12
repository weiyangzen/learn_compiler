# Research: sources/rust/compiler/rustc_codegen_ssa/src/codegen_attrs.rs

## Purpose

`codegen_attrs.rs` computes `CodegenFnAttrs` query results for local definitions. It translates parsed HIR attributes into backend-relevant flags and fields, applies crate and inheritance overrides, validates invalid combinations, and provides helper queries for sanitizer settings, `track_caller` inheritance, and inherited alignment.

## Important APIs and Data Structures

- `try_fn_sig` safely fetches a function signature only for definition kinds where doing so is valid.
- `InterestingAttributeDiagnosticSpans` records spans for attributes whose interactions are diagnosed after full attr processing.
- `process_builtin_attrs` translates built-in parsed attributes such as `#[cold]`, `#[export_name]`, `#[inline]`, `#[naked]`, `#[link_name]`, `#[link_ordinal]`, `#[target_feature]`, `#[track_caller]`, `#[used]`, sanitizer markers, allocator markers, Objective-C markers, externally implementable item markers, thread-local markers, and patchable function entry metadata.
- `apply_overrides` handles non-local effects: minimum function alignment, sanitizer query result replacement, trait-method alignment inheritance, naked function non-inlining, closure target-feature inheritance, crate-level `no_builtins`, inherited `track_caller`, and foreign-item default `NO_MANGLE`.
- `check_result` emits diagnostics for invalid or misleading final attr combinations.
- `handle_lang_items` applies special symbol treatment for lang items and rejects `#[no_mangle]` on internal language items.
- `codegen_fn_attrs` is the main query body.
- `sanitizer_settings_for`, `should_inherit_track_caller`, and `inherited_align` are additional query bodies installed by `provide`.

## Control Flow

The main query runs in four stages. First, `process_builtin_attrs` scans parsed HIR attributes and mutates a fresh `CodegenFnAttrs`. Second, `handle_lang_items` applies lang-item-specific symbol naming constraints. Third, `apply_overrides` adds settings derived from session options, parent definitions, trait prototypes, closure parents, crate attributes, and foreign item rules. Finally, `check_result` validates interactions such as `target_feature` with `inline(always)`, sanitizer settings with forced inlining, realtime sanitizer markers on async code, `link_name` with `link_ordinal`, and target features that must be enabled or disabled together.

`sanitizer_settings_for` recursively walks parents to inherit sanitizer settings and then applies local `#[sanitize]` on/off/rtsan overrides. Closure target-feature inheritance uses the parent definition's already-computed `codegen_fn_attrs` unless the closure is `inline(always)`.

## Dependencies

This file depends on `rustc_hir::attrs` for parsed attribute forms, `rustc_middle::middle::codegen_fn_attrs` for the output structure and flags, `rustc_session` for feature errors and lints, `rustc_target` for target OS checks, and crate-local `target_features` helpers for validation and parsing. Diagnostics are emitted via `crate::errors` and local `Diagnostic` structs.

## Integration Points

The query providers installed here are consumed by codegen, symbol mangling, optimization-level selection in `base.rs`, sanitizer lowering, and backend function declaration logic. The target-feature parsing path integrates with `target_features.rs`; sanitizer and realtime-sanitizer lints integrate with rustc lint infrastructure; foreign-item and externally implementable item logic feeds symbol/linkage behavior downstream.

## Risks

Attribute semantics are order-sensitive at the conceptual level even though the implementation stages isolate parsing, overrides, and validation. Closure target-feature inheritance has an explicit LLVM unsoundness guard around `inline(always)`. Foreign item symbol naming has exceptions for wasm imports and externally implementable items; changing these rules can break ABI or symbol resolution. Diagnostics that assume earlier attribute validation ran correctly use delayed bugs, so missed validation elsewhere can become ICE-adjacent failures here.

## Test and Build Signals

Signals include UI tests for invalid attribute combinations, target-feature tests on safe trait methods and tied features, sanitizer inheritance and lint tests, foreign item `link_name` and `link_ordinal` tests, lang item `no_mangle` diagnostics, and codegen tests confirming emitted linkage/alignment/inlining metadata. Builds on illumos, wasm, MSVC, and sanitizer-enabled configurations exercise target-specific branches.
