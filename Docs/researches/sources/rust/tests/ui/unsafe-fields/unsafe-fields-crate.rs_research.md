# Research: sources/rust/tests/ui/unsafe-fields/unsafe-fields-crate.rs

## Purpose

`sources/rust/tests/ui/unsafe-fields/unsafe-fields-crate.rs` is a rustc UI test focused on unsafe fields syntax, privacy, auto traits, and codegen checks. It provides negative diagnostic coverage for the source pattern named by `unsafe-fields-crate.rs`.

## Important APIs/Data Structures

Important declared items are `fn new_without_unsafe`, `fn operate_on_safe_field`, `fn set_unsafe_field`, `fn read_unsafe_field`, `fn ref_unsafe_field`, `fn destructure`, `fn set_unsafe_field_without_unsafe`, `fn read_unsafe_field_without_unsafe`, `fn ref_unsafe_field_without_unsafe`, `fn destructure_without_unsafe`. Imports and external crate hooks are `extern crate unsafe_fields_crate_dep`, `unsafe_fields_crate_dep::WithUnsafeField`. The source also exercises `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `fn new_without_unsafe`, `fn operate_on_safe_field`, `fn set_unsafe_field`, `fn read_unsafe_field`, `fn ref_unsafe_field`, `fn destructure`, plus 4 more. 4 explicit unsafe block(s) mark operations whose checking is part of the scenario. Inline `//~` annotations expect 5 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build: unsafe-fields-crate-dep.rs`. Configuration directives: `compile-flags: --crate-type=lib`. Source-level dependencies include `extern crate unsafe_fields_crate_dep`, `unsafe_fields_crate_dep::WithUnsafeField`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-fields/unsafe-fields-crate.rs`. Compiletest reads the directives (`compile-flags: --crate-type=lib`, `aux-build: unsafe-fields-crate-dep.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe fields syntax, privacy, auto traits, and codegen checks.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `compile-flags: --crate-type=lib`, `aux-build: unsafe-fields-crate-dep.rs`. Inline diagnostic markers: error=5. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-fields/unsafe-fields-crate.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
