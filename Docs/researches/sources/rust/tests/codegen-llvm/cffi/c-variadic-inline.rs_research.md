# Research: sources/rust/tests/codegen-llvm/cffi/c-variadic-inline.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for C variadic ABI lowering, FFI attributes and ABI lowering, inlining/linkage behavior, cold attribute propagation, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Test that the inline attributes are accepted on C-variadic functions. Currently LLVM is unable to inline C-variadic functions, but that is valid because despite the name even `#[inline(always)]` is just a hint.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C opt-level=3`.
- Crate attributes: `feature(c_variadic)`.
- Declared Rust items: function `inline_always`, function `inline`, function `inline_never`, function `cold`, function `helper`, function `main`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 5 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C opt-level=3.
- Representative FileCheck signals: `call c_variadic_inline::inline_always`; `call c_variadic_inline::inline`; `call c_variadic_inline::inline_never`; `call c_variadic_inline::cold`.
- Source size: 47 line(s); report generated for work item `group_007209` using only the listed source file.
