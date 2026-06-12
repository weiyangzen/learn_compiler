# Research: sources/rust/tests/ui/extern/extern-methods.rs

## Purpose
This report covers only the listed source file. The file runs extern ABI methods in traits, impls, and inherent impls on x86.

## Important APIs/Data Structures
Key source-level items detected:
- `trait A {`
- `extern "fastcall" fn test1(i: i32);`
- `extern "C" fn test2(i: i32);`
- `struct S;`
- `impl S {`
- `extern "stdcall" fn test3(i: i32) {`
- `impl A for S {`
- `extern "fastcall" fn test1(i: i32) {`
- `extern "C" fn test2(i: i32) {`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- only-x86

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Calling-convention coverage is target-specific and may be skipped or behave differently outside the intended architecture.

## Test/Build Signals
- //@ run-pass
- //@ only-x86
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
