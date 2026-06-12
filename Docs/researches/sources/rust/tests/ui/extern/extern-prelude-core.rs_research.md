# Research: sources/rust/tests/ui/extern/extern-prelude-core.rs

## Purpose
This report covers only the listed source file. The file checks core remains reachable through the extern prelude in a no_std crate with std renamed.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate std as other;`
- `mod foo {`
- `pub fn test() {`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- crate attribute `#![no_std]`
- extern crate std
- core library paths via `core::`

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- #![no_std]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
