# Research: sources/rust/library/std/tests/type-name-unsized.rs

## Purpose
This regression test verifies that `std::any::type_name` and a generic `type_name_of_val` helper produce stable names for unsized types, trait objects, DST structs, associated types, functions, closures, and `impl Trait` return values.

## Important APIs/Data Structures
- `std::any::type_name::<T>()` is the primary API.
- `type_name_of_val<T>(_: T)` extracts the inferred type name of a value.
- `NT(str)` and `DST { b: str }` are custom unsized types.
- `Trait` with `type Assoc` checks associated type naming.
- `Foo`, `Foo::new`, `<Foo as Debug>::fmt`, and `foo() -> impl Debug` cover function item and opaque return type names.

## Control Flow
The `check!` macro has type and value forms. `type_name_unsized` calls it for each representative type/value, then invokes `bar::<i32>()` to verify generic associated type naming.

## Dependencies
The file depends on `std::fmt::Debug` and `std::any::type_name`. No external or project-local helpers are used.

## Integration Points
It integrates with compiler/runtime reflection behavior exposed by `std::any`. The expected strings include module paths and core/alloc paths, so it also reflects naming conventions produced by the compiler.

## Risks
The test is brittle by design: valid internal path or formatting changes can require expectation updates. It is not testing memory layout of unsized values, only type-name rendering.

## Test/Build Signals
The single `#[test]` passes when type-name generation preserves the expected strings for unsized and inferred types.
