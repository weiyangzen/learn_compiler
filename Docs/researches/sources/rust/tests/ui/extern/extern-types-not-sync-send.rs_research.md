# Research: sources/rust/tests/ui/extern/extern-types-not-sync-send.rs

## Purpose
This report covers only the listed source file. The file checks extern opaque types are not Send or Sync by default.

## Important APIs/Data Structures
Key source-level items detected:
- `type A;`
- `fn assert_sync<T: PointeeSized + Sync>() {}`
- `fn assert_send<T: PointeeSized + Send>() {}`
- `fn main() {`
Expected diagnostic markers include:
- `//~^ ERROR \`A\` cannot be shared between threads safely [E0277]`
- `//~^ ERROR \`A\` cannot be sent between threads safely [E0277]`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- feature gate(s): extern_types, sized_hierarchy
- standard library paths via `std::`

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- #![feature(extern_types, sized_hierarchy)]
- Diagnostic markers counted in source: errors/explicit error text=2, warnings=0, notes/help=0.
