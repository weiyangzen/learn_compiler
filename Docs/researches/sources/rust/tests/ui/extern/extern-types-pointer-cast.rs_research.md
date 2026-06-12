# Research: sources/rust/tests/ui/extern/extern-types-pointer-cast.rs

## Purpose
This report covers only the listed source file. The file runs pointer-to-integer casts for extern types and wrappers with extern tails.

## Important APIs/Data Structures
Key source-level items detected:
- `type A;`
- `struct Foo {`
- `struct Bar<T: PointeeSized> {`
- `const MAGIC: usize = 0xdeadbeef;`
- `const MAGIC: usize = 0x12345678deadbeef;`
- `fn main() {`
- `assert_eq!((MAGIC as *const A) as usize, MAGIC);`
- `assert_eq!((MAGIC as *const Foo) as usize, MAGIC);`
- `assert_eq!((MAGIC as *const Bar<A>) as usize, MAGIC);`
- `assert_eq!((MAGIC as *const Bar<Bar<A>>) as usize, MAGIC);`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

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
