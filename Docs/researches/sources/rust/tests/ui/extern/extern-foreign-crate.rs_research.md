# Research: sources/rust/tests/ui/extern/extern-foreign-crate.rs

## Purpose
This report covers only the listed source file. The file minimal run-pass coverage for renaming std via extern crate.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate std as mystd;`
- `pub fn main() {}`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- extern crate std

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
