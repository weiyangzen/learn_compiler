# Research: sources/rust/tests/ui/extern/extern-vectorcall.rs

## Purpose
This report covers only the listed source file. The file runs vectorcall ABI functions and trait methods across x86/x86_64 revisions.

## Important APIs/Data Structures
Key source-level items detected:
- `trait A {`
- `extern "vectorcall" fn test1(i: i32);`
- `struct S;`
- `impl A for S {`
- `extern "vectorcall" fn test1(i: i32) {`
- `extern "vectorcall" fn test2(i: i32) {`
- `fn main() {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- revisions: x64 x32
- [x64]only-x86_64
- [x32]only-x86
- [x32]compile-flags: -Ctarget-feature=+sse2
- feature gate(s): abi_vectorcall

## Integration Points
- Compiletest mode: run-pass.
- Revision-specific compile flags multiply this source into several compiletest cases.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Calling-convention coverage is target-specific and may be skipped or behave differently outside the intended architecture.

## Test/Build Signals
- //@ run-pass
- //@ revisions: x64 x32
- //@ [x64]only-x86_64
- //@ [x32]only-x86
- //@ [x32]compile-flags: -Ctarget-feature=+sse2
- #![feature(abi_vectorcall)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
