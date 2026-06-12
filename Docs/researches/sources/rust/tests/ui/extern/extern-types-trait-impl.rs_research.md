# Research: sources/rust/tests/ui/extern/extern-types-trait-impl.rs

## Purpose
This report covers only the listed source file. The file checks trait impls and trait bounds over extern opaque types.

## Important APIs/Data Structures
Key source-level items detected:
- `type A;`
- `trait Foo: PointeeSized {`
- `fn foo(&self) {}`
- `impl Foo for A {`
- `fn assert_foo<T: PointeeSized + Foo>() {}`
- `fn use_foo<T: PointeeSized + Foo>(x: &dyn Foo) {`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- feature gate(s): extern_types, sized_hierarchy
- standard library paths via `std::`

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- //@ run-pass
- #![allow(dead_code)]
- #![feature(extern_types, sized_hierarchy)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
