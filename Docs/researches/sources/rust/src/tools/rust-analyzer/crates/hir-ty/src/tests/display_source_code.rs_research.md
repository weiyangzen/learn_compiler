# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/display_source_code.rs

## Purpose
This file tests source-code rendering for inferred types. Unlike ordinary type inference tests that can print canonical internal forms, these cases assert the user-facing textual form returned by the display/source-code path. The suite covers path qualification, default type parameter elision, `impl Trait`, `dyn Trait`, sized bounds, projections, generic associated type bindings, function definitions, constructors, enum variants, and placeholders.

## Important APIs/Data Structures
- `check_types_source_code` is the only imported helper and validates inline expected rendered type strings.
- Fixtures use structs with default parameters, raw pointers, return-position and argument-position `impl Trait`, trait objects, associated types, GATs, fn items, tuple structs, enum variants, and `_` placeholders.
- Expected outputs include forms such as `Foo<i32>`, `*const impl Unpin`, `&(dyn A<Assoc = ()> + Send + 'static)`, and `<T as Foo<i32>>::Assoc<usize>`.

## Control Flow
Every test feeds a fixture into `check_types_source_code`. The helper infers types for marked expressions or annotations and asks the type display layer to render those types back as Rust-like source. Tests then compare the rendered result against the inline comments. The suite progresses from simple path qualification and default parameter omission to more complex cases involving trait-object ordering, sized-bound elision, parenthesized raw pointer `impl Trait`, projection argument ordering, and placeholder resolution.

## Dependencies
- Depends on the hir-ty type display/source-code renderer through the shared test helper.
- Relies on name resolution for module-qualified paths and trait/projection paths.
- Relies on inference and lowering for APIT/RPIT, fn item types, constructor function types, and placeholder substitutions.
- Fixtures use `minicore: sized` where sized-bound rendering must match Rust surface rules.

## Integration Points
These tests protect the boundary between internal type representation and editor-facing display strings. That boundary is used by rust-analyzer features such as inlay hints, hover, type annotations, and diagnostics. The file also integrates with trait object and impl-trait normalization because renderer decisions, such as hiding default `Sized` or preserving `?Sized`, depend on semantic type information.

## Risks
- Rendering is intentionally user-facing, so small formatting changes can break tests even when inference is unchanged.
- Default parameter and bound elision can become incorrect if new special cases are added to the display layer without updating source-code rendering.
- Trait object ordering and projection argument ordering are easy to regress because internal ordering may differ from the canonical user-visible order.
- `dyn for<'a>` has a fixture marked with a FIXME-style expectation, so it documents a known limitation as well as desired stability.

## Test/Build Signals
The file contains 13 `#[test]` cases. Passing it signals that inferred types can still be rendered into stable, source-like strings for common and advanced Rust type forms.
