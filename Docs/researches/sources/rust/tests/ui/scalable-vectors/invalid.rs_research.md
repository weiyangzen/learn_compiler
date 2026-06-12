# Research: sources/rust/tests/ui/scalable-vectors/invalid.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `invalid`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- static `_X`
- const `_Y`
- type `Foo`
- enum `Bar`
- struct `Qux`
- union `FooBar`
- trait `FooBaz`
- trait `FooQux`
- macro `barqux`
- fn `barqux`
- fn `async_foo`
- fn `main`
- struct `ArgNotLit`
- struct `ArgMultipleLits`
- struct `ArgKind`
- struct `CountTooLarge`
- struct `Okay`
- struct `OkayNoArg`
- Attributes present: `#![allow(internal_features, unused_imports, unused_macros)]`, `#![feature(extern_types)]`, `#![feature(gen_blocks)]`, `#![feature(rustc_attrs)]`, `#![feature(stmt_expr_attributes)]`, `#![feature(trait_alias)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector("4")]`, `#[rustc_scalable_vector(4, 2)]`, `#[rustc_scalable_vector(count = "4")]`, `#[rustc_scalable_vector(65536)]`, `#[rustc_scalable_vector]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::vec::Vec`.
- Extern crates: `std as other_std`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2024`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `edition: 2024`, `only-aarch64`.
- Inline diagnostic expectation markers: 39.
- Crate/item attributes influencing the build: `#![allow(internal_features, unused_imports, unused_macros)]`, `#![feature(extern_types)]`, `#![feature(gen_blocks)]`, `#![feature(rustc_attrs)]`, `#![feature(stmt_expr_attributes)]`, `#![feature(trait_alias)]`, `#[rustc_scalable_vector(4)]`, `#[rustc_scalable_vector("4")]`, `#[rustc_scalable_vector(4, 2)]`, `#[rustc_scalable_vector(count = "4")]`, plus 2 more.
- Platform/configuration tokens seen in source: `aarch64`.
- Source size: 164 line(s), 5451 byte(s), from the listed file only.
