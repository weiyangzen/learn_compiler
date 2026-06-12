# Research: sources/rust/tests/ui/extern/extern-type-diag-not-similar.rs

## Purpose
This report covers only the listed source file. The file checks extern type auto-trait diagnostics do not suggest unrelated extern types as similar.

## Important APIs/Data Structures
Key source-level items detected:
- `type ShouldNotBeMentioned;`
- `type Foo;`
- `unsafe impl Send for ShouldNotBeMentioned {}`
- `fn assert_send<T: Send + PointeeSized>() {}`
- `fn main() {`
Expected diagnostic markers include:
- `//~^ ERROR \`Foo\` cannot be sent between threads safely`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- feature gate(s): extern_types, sized_hierarchy
- standard library paths via `std::`

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- #![feature(extern_types, sized_hierarchy)]
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
