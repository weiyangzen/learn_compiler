# Research: sources/rust/tests/ui/extern/extern-types-unsized.rs

## Purpose
This report covers only the listed source file. The file checks extern types and structs ending in them are unsized.

## Important APIs/Data Structures
Key source-level items detected:
- `type A;`
- `struct Foo {`
- `struct Bar<T: ?Sized> {`
- `fn assert_sized<T>() {}`
- `fn main() {`
Expected diagnostic markers include:
- `//~^ ERROR the size for values of type`
- `//~^ ERROR the size for values of type`
- `//~^ ERROR the size for values of type`
- `//~| ERROR the size for values of type \`A\` cannot be known`
- `//~^ ERROR the size for values of type`
- `//~| ERROR the size for values of type \`A\` cannot be known`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- feature gate(s): extern_types

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (6 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- #![feature(extern_types)]
- Diagnostic markers counted in source: errors/explicit error text=6, warnings=0, notes/help=0.
