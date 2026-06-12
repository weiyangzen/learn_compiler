# Research: sources/rust/tests/ui/expr/scope.rs

## Purpose
This report covers only the listed source file. The file regresses edition-2015 absolute path resolution through return ::f().

## Important APIs/Data Structures
Key source-level items detected:
- `pub fn f() { }`
- `pub fn main() { return ::f(); }`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly.

## Dependencies
- edition:2015

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.

## Test/Build Signals
- //@ edition:2015
- //@ run-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
