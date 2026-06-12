# Research: sources/rust/tests/ui/scalable-vectors/illformed-element-type.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `illformed-element-type`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- enum `Bar`
- union `Baz`
- struct `TyChar`
- struct `TyConstPtr`
- struct `TyMutPtr`
- struct `TyStruct`
- struct `TyEnum`
- struct `TyUnion`
- struct `TyForeign`
- struct `TyArray`
- struct `TySlice`
- struct `TyRef`
- struct `TyFnPtr`
- struct `TyDyn`
- struct `TyNever`
- struct `TyTuple`
- type `ValidAlias`
- type `InvalidAlias`
- struct `TyValidAlias`
- Plus 5 additional source-derived item(s) of the same kind.
- Attributes present: `#![allow(internal_features)]`, `#![feature(extern_types)]`, `#![feature(never_type)]`, `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector(2)]`.

## Control Flow
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Notable library paths referenced: `std::io`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: --crate-type=lib`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `compile-flags: --crate-type=lib`, `only-aarch64`.
- Inline diagnostic expectation markers: 15.
- Crate/item attributes influencing the build: `#![allow(internal_features)]`, `#![feature(extern_types)]`, `#![feature(never_type)]`, `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector(2)]`.
- Platform/configuration tokens seen in source: `aarch64`.
- Source size: 94 line(s), 2549 byte(s), from the listed file only.
