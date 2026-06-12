# Research: sources/rust/tests/ui/extern/extern-prelude-std.rs

## Purpose
This report covers only the listed source file. The file checks std is available through the extern prelude from a nested module.

## Important APIs/Data Structures
Key source-level items detected:
- `mod foo {`
- `pub fn test() {`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- standard library paths via `std::`

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.

## Test/Build Signals
- //@ run-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
